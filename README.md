# devops-ci-app

Учебное Flask-приложение для практической работы №10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

Публикация образа выполняется только из main.
В Pull Request выполняются проверки без публикации.

- Проверка работоспособности: `/health`.
- Образ: `ghcr.io/kensh1ngg/devops-ci-app`.
- Workflow: `.github/workflows/ci.yml`.
