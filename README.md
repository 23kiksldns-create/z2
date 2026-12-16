# CI-машина для тестов AUREVIX Z2

Публичный вспомогательный репозиторий для запуска тяжёлых автоматических проверок игры **AUREVIX Z2 (Aether Bloom)** на бесплатных GitHub Actions раннерах (`ubuntu-latest`, а для задачи `safari` — `macos-latest`).

- Основной репозиторий игры: `tswetc/aurevix-zcode-z2` (ветка `main`)
- Запуск только вручную (`workflow_dispatch`) через `qa/ci/ci.sh` из основного репозитория
- Хранятся только 3 последних снимка (`snap-<commit>`) в Releases; артефакты прогонов хранятся 7 дней
