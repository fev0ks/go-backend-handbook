# CI/CD

Автоматизация сборки, тестирования и деплоя Go-сервисов.

## Материалы

- [01 Концепции](./01-concepts.md) — CI vs CD, анатомия пайплайна, triggers, runners, secrets, deployment strategies
- [02 Сквозной деплой и секреты](./02-end-to-end-deploy-and-secrets.md) — путь от коммита до Pod: секреты пайплайна и приложения, OIDC, helm upgrade и GitOps, ESO, окружения, ротация, диагностика

### GitHub Actions

- [GitHub Actions →](./github-actions/README.md)
  - Синтаксис и концепции
  - Go pipeline (PR + main)
  - Кеширование Go modules и Docker
  - Docker и реестры образов
  - Secrets и OIDC (без long-lived keys)
  - Монорепо и dynamic matrix

### GitLab CI

- [GitLab CI →](./gitlab-ci/README.md)
  - Синтаксис и концепции
  - Go pipeline
  - Кеш и артефакты
  - Docker и Container Registry (DinD, Kaniko)
  - Secrets, environments, OIDC, Vault
