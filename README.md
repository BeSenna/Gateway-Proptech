# API Gateway — PropTech

O **gateway** é a "portaria" do sistema PropTech. O site (frontend) chama **um único endereço**; o gateway descobre qual
microsserviço deve receber cada chamada, confere o token de quem está pedindo e encaminha a requisição.

Três ideias para guardar:

- **Ele encaminha, não redireciona.** O navegador nunca descobre o endereço interno dos serviços (isso é um *proxy*).
- **Ele não tem regra de negócio.** Quem decide o que cada perfil pode fazer são os microsserviços.
- **Ele não tem banco de dados.** A lista de APIs que ele conhece fica num arquivo (`data/apis.json`), editado por um painel.

```
Frontend ──► Gateway (7521) ──┬──► MS Moradores  (7522)
 /condominio/gateway/...      ├──► MS Financeiro (7523)
                              └──► MS Serviços   (7524)
```

| | |
|---|---|
| Tecnologia | Node.js + Express + `jsonwebtoken` |
| Porta | **7521** |
| Endereço público | <http://academico3.rj.senac.br/condominio/gateway> |
| Painel de administração | `/admin` (veja [abaixo](#painel-de-cadastro-de-apis-admin)) |

## Sumário

- [Conceitos que ajudam a ler este README](#conceitos-que-ajudam-a-ler-este-readme)
- [Como a chamada é encaminhada](#como-a-chamada-é-encaminhada)
- [Painel de cadastro de APIs](#painel-de-cadastro-de-apis-admin)
- [Segredos no Infisical](#segredos-no-infisical)
- [Rodando na sua máquina](#rodando-na-sua-máquina)
- [Docker e Jenkins](#docker-e-jenkins)
- [Testes](#testes)
- [Estrutura do código](#estrutura-do-código)
- [Segurança (resumo)](#segurança-resumo)
- [Problemas comuns](#problemas-comuns)

## Conceitos que ajudam a ler este README

| Termo | O que significa aqui |
|---|---|
| **Gateway** | Ponto de entrada único: todas as chamadas do site passam por ele |
| **Proxy** | Quem repassa a chamada em nome do cliente e devolve a resposta |
| **Prefixo** | A primeira parte do caminho (`/morador`, `/financeiro`) que diz para qual API a chamada vai |
| **Destino** | O endereço interno do serviço que recebe a chamada (ex.: `http://10.136.38.50:7522`) |
| **JWT / token** | Comprovante de login enviado em `Authorization: Bearer <token>` |
| **Rota pública** | Rota que passa sem token (ex.: o próprio login) |
| **Infisical** | O cofre onde ficam as senhas e chaves, fora do código |
| **Hash de senha** | A senha "embaralhada" de um jeito que não dá para desfazer; só o hash é guardado |

## Como a chamada é encaminhada

### Exemplos

| O frontend chama | O gateway encaminha para | Token? |
|---|---|---|
| `POST /condominio/gateway/morador/auth/login` | `MS Moradores` → `POST /auth/login` | não (rota pública cadastrada) |
| `POST /condominio/gateway/morador/auth/refresh` | `MS Moradores` → `POST /auth/refresh` | não (rota pública cadastrada) |
| `POST /condominio/gateway/morador/auth/logout` | `MS Moradores` → `POST /auth/logout` | não (rota pública cadastrada) |
| `GET /condominio/gateway/morador/bloco` | `MS Moradores` → `GET /bloco` | sim |
| `GET /condominio/gateway/financeiro/cobrancas` | `MS Financeiro` → `GET /cobrancas` | sim |
| `GET /condominio/gateway/health` | resposta do próprio gateway | não |
| `GET /condominio/gateway/admin` | painel de cadastro de APIs | login do painel |

### O caminho de uma chamada, passo a passo

Cada requisição passa por estas etapas, nesta ordem. Se uma etapa recusa, as seguintes não acontecem.

1. **Normaliza o caminho** (junta barras duplicadas e aceita o caminho com ou sem o prefixo público).
2. **Registra no log** método, caminho e status (nunca token, query ou corpo).
3. **`/health` e `/admin`** são respondidos pelo próprio gateway.
4. **Recusa `..` e `.`** no caminho (`400`), para ninguém escapar do caminho base do serviço.
5. **Procura a API cadastrada** cujo prefixo casa (vale o prefixo mais longo entre as ativas). Não achou ou está
   inativa: `404`.
6. **Confere se a rota é pública** (regra `MÉTODO /caminho` cadastrada para aquela API).
7. **Se não for pública, confere o token**: assinatura (HS256, com o mesmo `JWT_SECRET` dos microsserviços) e validade.
   Sem token, inválido ou expirado: `401`.
8. **Encaminha** (proxy em *streaming*), acrescentando `X-Forwarded-*`, com limite de 30 s.
   Serviço fora do ar: `502`. Serviço lento: `504`.

### Regras que vale saber

1. O **prefixo** (`/morador`) escolhe a API; o resto do caminho, o método, o corpo e a query seguem para o serviço.
   O **destino** pode ter caminho base (só se o serviço usar prefixo; Moradores e Financeiro não usam, então o destino deles é só `http://<IP-INTERNO>:porta`).
2. Rotas **protegidas** exigem `Authorization: Bearer <token>`. O gateway **não** pede login de novo e **não substitui**
   a validação dos serviços: cada microsserviço continua protegendo as suas rotas.
3. **Rotas públicas** (login, renovação de sessão, saúde) são cadastradas por API, no formato `MÉTODO /caminho`
   (`GET /docs/*` libera tudo abaixo de `/docs`). Para o **MS Moradores** são: `POST /auth/login`,
   `POST /auth/refresh`, `POST /auth/logout` e `GET /health`. O `refresh` e o `logout` precisam ser públicos porque o
   token de acesso costuma já ter vencido quando são chamados (quem os protege é o refresh token, validado pelo
   MS Moradores).
   > **Atenção:** essa lista só entra sozinha na **primeira subida** (semente). Se a API "MS Moradores" já está
   > cadastrada (arquivo `data/apis.json`), abra `/admin`, edite-a e acrescente `POST /auth/refresh` e
   > `POST /auth/logout` em *Rotas públicas*. Vale na hora, sem reiniciar.
4. Respostas de erro do próprio gateway: `400` caminho inválido, `401` token ausente/inválido/expirado, `404` rota ou
   API inexistente ou inativa, `502` serviço fora do ar, `504` serviço lento (30 s).

> **Sobre o proxy do servidor.** O servidor da faculdade retira `/condominio/gateway` e repassa o resto com uma barra a
> mais (`//morador/...`). O gateway normaliza as barras e aceita o caminho **com ou sem** o prefixo público, então
> funciona nos dois casos (variável `GATEWAY_PREFIXO`, padrão `/condominio/gateway`).

## Painel de cadastro de APIs (`/admin`)

Uma tela para o desenvolvedor **cadastrar, editar, ativar/desativar, testar e excluir** APIs, sem mexer em código nem
reiniciar o gateway (vale na hora). Cada API tem:

- nome e prefixo público (ex.: `/morador`);
- destino (endereço interno);
- caminho de teste de saúde;
- se exige token;
- rotas públicas;
- se está ativa.

O botão **Testar** faz um `GET` no destino e mostra o resultado.

**Como o painel é protegido**

- Entrada com **usuário e senha próprios** do gateway (`ADMIN_USUARIO` / `ADMIN_SENHA_HASH`); não depende de nenhum
  microsserviço.
- O token do painel usa um segredo **próprio** (`ADMIN_JWT_SECRET`) e vale 2 h: um token de morador não abre o painel e o
  do painel não vale nas APIs.
- Login com limite de tentativas (10 erros → bloqueio de 15 min), página com CSP por requisição e sem cache.
- Na primeira subida, se `MORADOR_API_URL`, `FINANCEIRO_API_URL` ou `SERVICOS_API_URL` existirem, essas APIs já aparecem
  cadastradas.

## Segredos no Infisical

Obrigatório (padrão do projeto): nada de segredo no código, no `.env` versionado ou no `docker-compose.yml`.
Crie estes segredos no ambiente `dev` do projeto do gateway. O gateway **não sobe** sem os quatro primeiros:

| Segredo | Valor |
|---|---|
| `JWT_SECRET` | **o mesmo** do MS Moradores/Financeiro/Serviços (se for diferente, tudo dá `401`) |
| `ADMIN_USUARIO` | usuário do painel |
| `ADMIN_SENHA_HASH` | gerado por `npm run hash-senha` (guarde só o hash, nunca a senha) |
| `ADMIN_JWT_SECRET` | texto longo e aleatório, **diferente** do `JWT_SECRET` |
| `MORADOR_API_URL` | `http://<IP-INTERNO>:7522` (endereço interno do Moradores) |
| `FINANCEIRO_API_URL` | `http://<IP-INTERNO>:7523` (endereço interno do Financeiro, sem caminho) |
| `SERVICOS_API_URL` | vazio por enquanto |
| `PORT` | `7521` (opcional) |

Variáveis opcionais: `GATEWAY_PREFIXO` (padrão `/condominio/gateway`), `DATA_DIR` (onde fica o `apis.json`; no Docker é
o volume `/app/data`), `PROXY_TIMEOUT_MS` (padrão `30000`) e `ADMIN_TOKEN_EXPIRA` (padrão `2h`).

Para gerar um valor aleatório para o `ADMIN_JWT_SECRET`:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

## Rodando na sua máquina

Você precisa de **Node.js** (22 ou superior; o Docker usa o 24) e acesso ao Infisical do projeto.

```bash
npm install
npx infisical login         # uma vez; abre o navegador
npm run hash-senha          # pede a senha (não aparece na tela) e imprime o ADMIN_SENHA_HASH para colar no Infisical
npm run start:dev           # = infisical run --env=dev -- node --watch src/server.js
```

Abra <http://localhost:7521/admin>. Para testar o roteamento com o frontend local, aponte a variável
`NEXT_PUBLIC_API_URL` do frontend para o gateway (veja abaixo).

**Sem Infisical** (só para um teste rápido): copie `.env.example` para `.env`, preencha e rode `npm start`.

### E o frontend?

O frontend já usa `NEXT_PUBLIC_API_URL=/condominio/gateway/morador` e
`NEXT_PUBLIC_FINANCEIRO_API_URL=/condominio/gateway/financeiro`. Com o gateway no ar e as APIs cadastradas com os
prefixos `/morador` e `/financeiro`, **nada muda no frontend em produção**. No desenvolvimento local o frontend continua
podendo chamar os serviços direto; o gateway é opcional na sua máquina.

## Docker e Jenkins

Para subir o gateway em container na sua máquina:

```bash
npx infisical run --env=dev -- docker compose up --build     # http://localhost:7521
```

**Dados do painel.** O cadastro de APIs fica no volume Docker `gateway-data` (`/app/data/apis.json`) e **sobrevive a
deploys**. Não rode `docker compose down -v` no servidor: isso apaga o volume.

**Deploy automático.** O `Jenkinsfile` (agente Linux) segue o do MS Moradores. Em cada execução ele:

1. baixa a branch `main` do GitHub;
2. busca os segredos no Infisical (credencial do Jenkins `tokenbernardocondominiogateway`, criada pelo professor) e
   grava um `.env` temporário;
3. valida o `docker-compose.yml` e constrói a imagem;
4. sobe o container `proptech-gateway`;
5. confere se o container está rodando e se o `/health` responde;
6. apaga o `.env`, para não deixar segredos no disco do Jenkins.

> O `.env` gerado pelo Infisical passa pelo Docker Compose. Por isso o hash de senha do painel usa `:` e não `$`
> (o Compose interpretaria o `$`).

## Testes

```bash
npm test      # 20 testes: roteamento, token, barra dupla, 502/504, painel, validações, persistência, senha, configuração
```

Os testes usam serviços de destino falsos; não precisam de banco, Infisical nem rede.

## Estrutura do código

```
src/server.js          sobe o servidor (lê config, abre o cadastro, escuta a porta)
src/app.js             Express: normaliza caminho → /health → /admin → procura API → token → proxy
src/config.js          variáveis de ambiente (segredos obrigatórios, sem valor padrão)
src/store.js           cadastro de APIs (apis.json gravado de forma atômica), validações e regras públicas
src/proxy.js           encaminhamento em streaming (http/https), timeout, 502/504
src/token.js           validação do JWT (HS256)
src/caminho.js         normalização de barras/prefixo e bloqueio de ".."
src/senha.js           hash scrypt da senha do painel
src/admin/rotas.js     API do painel (login + CRUD + testar)
src/admin/painel.html  a tela (uma página só, sem arquivos externos)
scripts/hash-senha.js  gera o ADMIN_SENHA_HASH
test/                  testes do gateway e do painel
```

## Segurança (resumo)

- **HTTPS:** o servidor da faculdade ainda publica em `http`; quando houver HTTPS, nada muda no gateway.
- **Segredos** só no Infisical. Os logs registram método, caminho e status, **nunca** token, query ou corpo.
- **O gateway não é a única barreira:** os microsserviços continuam validando o token.
- **Só o administrador do painel cadastra destinos.** Endereços `169.254.x.x`, usuário/senha na URL e parâmetros na URL
  são recusados.
- **Cabeçalhos de identidade:** o gateway repassa `Authorization` ao serviço, mas não confia em nenhum cabeçalho de
  identidade vindo do cliente.

## Problemas comuns

| Sintoma | Causa provável e o que fazer |
|---|---|
| Gateway não sobe: `X não definida` | Falta o segredo no Infisical (veja a [tabela](#segredos-no-infisical)) |
| `401` em tudo, até logo depois do login | O `JWT_SECRET` do gateway é diferente do usado pelo MS Moradores. Deixe os dois iguais |
| `401` ao renovar a sessão ou sair | `POST /auth/refresh` e `POST /auth/logout` não estão nas *Rotas públicas* do MS Moradores no painel |
| `404 Rota não encontrada no Gateway` | Prefixo não cadastrado ou API desativada no painel |
| `502 Serviço de destino indisponível` | Destino errado ou fora do ar (use o botão **Testar** no painel) |
| `504` | O serviço demorou mais de 30 s para responder |
| Painel: "Muitas tentativas" | 10 senhas erradas seguidas; aguarde 15 min |
| Cadastro de APIs sumiu depois do deploy | O volume `gateway-data` foi removido (`down -v`); recadastre no painel |
