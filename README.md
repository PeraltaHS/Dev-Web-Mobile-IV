# Dev-Web-Mobile-IV

Projeto da disciplina Desenvolvimento de Sistemas para Web/Mobile IV — Engenharia de Software (UGV).

## Estrutura do projeto

```
src/             código da API (Node.js ou Python)
db/migrations/   scripts SQL versionados
docs/            documentação (REQUISITOS.md e demais documentos)
tests/           testes automatizados (a partir da aula 09)
.env.example     modelo das variáveis de ambiente, sem segredos
docker-compose.yml
```

## Como rodar

1. Copie `.env.example` para `.env` e preencha as variáveis.
2. Suba os serviços:

```bash
docker-compose up
```

## Fluxo de contribuição

- Nada é commitado direto na `main`.
- Cada tarefa nasce como issue, é feita em uma branch (`docs/...`, `feature/...`, `fix/...`) e entra via Pull Request revisado.
- Commits seguem o padrão [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`...).

Veja `docs/REQUISITOS.md` para os requisitos do sistema.
