# ci-workflows

Workflow de CI/CD partilhado pelas minhas apps. Não depende da linguagem: só usa o Docker.

## Como usar

1. Na app, criar `.github/workflows/ci-cd.yml`:

   ```yaml
   name: CI/CD
   on:
     push:
       branches: [main]
     pull_request:
       branches: [main]

   jobs:
     pipeline:
       uses: JucianoSilva153/ci-workflows/.github/workflows/docker-deploy.yml@v1
       permissions:
         contents: read
         packages: write
       secrets:
         DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
   ```

2. No repositório da app, criar o secret `DEPLOY_SSH_KEY`.
3. Na VPS, criar `/opt/apps/<app>/` com `compose.yml`, `deploy.conf` e `.env`.

## O que cada app tem de cumprir

- Um `Dockerfile` na raiz, com um estágio chamado `test` que falha se os testes falharem.
- A imagem final escuta na porta `8080`.
- `GET /health` responde `200` quando a app está pronta.

## O que acontece

| Evento | Testes | Imagem no GHCR | Deploy |
|---|---|---|---|
| Pull request | Sim | Não | Não |
| Push na `main` | Sim | Sim | Sim |

Se a versão nova não ficar saudável em 90 segundos, a VPS volta à anterior e o workflow falha.
A volta não desfaz alterações à base de dados: as migrações devem ser compatíveis com a versão anterior.

## Opções

| Input | Por omissão |
|---|---|
| `app` | Nome do repositório em minúsculas |
| `image` | `ghcr.io/jucianosilva153/<app>` |
| `deploy` | `true` (`false` corre só os testes) |

Este repositório é público: nunca pôr aqui senhas, chaves privadas ou tokens.
