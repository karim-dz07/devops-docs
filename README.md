# devops-docs

[Руководство](https://karim-dz07.github.io/devops-docs/) собирается из docs/ по mkdocs.yml. Установите зависимости командой `python -m pip install -r requirements-dev.txt`. Проверки из .github/workflows/quality.yml можно повторить через `python -m pylint src/status.py --score=no` и `mkdocs build --strict`. Сайт из site/ публикуется через .github/workflows/pages.yml и не хранится в Git.
