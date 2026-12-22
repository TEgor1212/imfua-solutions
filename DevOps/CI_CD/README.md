# DevOps / CI-CD — решения (GitHub Actions)

Список расположен **в том же порядке**, что и в README преподавателя: https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/README.md

## Навигация
- [⬅️ К корню репозитория](../../README.md)

## Пайплайны (порядок как у преподавателя)

| № | Решение (1 клик) | Репозиторий / условие | Run / Actions | Статус |
|---:|---|---|---|---|
| 1 | [CI — Первый Pipeline](https://github.com/TEgor1212/my-first-cicd) | [my-first-cicd](https://github.com/TEgor1212/my-first-cicd) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/hello.md) | [run](https://github.com/TEgor1212/my-first-cicd/actions/runs/44811058407) | success |
| 2 | [CI — Пайплайн для Python](https://github.com/TEgor1212/cicd-python-app) | [cicd-python-app](https://github.com/TEgor1212/cicd-python-app) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/Python.md) | [run](https://github.com/TEgor1212/cicd-python-app/actions/runs/50705695836) | success |
| 3 | [CI — Node.js / TypeScript – REST API с тестами](https://github.com/TEgor1212/cicd-node-app) | [cicd-node-app](https://github.com/TEgor1212/cicd-node-app) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/NodeJS.md) | [run](https://github.com/TEgor1212/cicd-node-app/actions/runs/50705703380) | success |
| 4 | [CI — Go](https://github.com/TEgor1212/cicd-go-app) | [cicd-go-app](https://github.com/TEgor1212/cicd-go-app) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/Go.md) | [run](https://github.com/TEgor1212/cicd-go-app/actions/runs/50705709795) | success |
| 5 | [CI — Rust (консольная утилита)](https://github.com/TEgor1212/cicd-rust-app) | [cicd-rust-app](https://github.com/TEgor1212/cicd-rust-app) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/Rust_CI_1.md) | [run](https://github.com/TEgor1212/cicd-rust-app/actions/runs/50705715720) | success |
| 6 | [CI — PHP с MySQL](https://github.com/TEgor1212/cicd-php-app) | [cicd-php-app](https://github.com/TEgor1212/cicd-php-app) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/PHP.md) | [run](https://github.com/TEgor1212/cicd-php-app/actions/runs/50706446546) | success |
| 7 | [CI — C++](https://github.com/TEgor1212/cicd-cpp-app) | [cicd-cpp-app](https://github.com/TEgor1212/cicd-cpp-app) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/cpp.md) | [run](https://github.com/TEgor1212/cicd-cpp-app/actions/runs/50705727625) | success |
| 8 | [CI — Hello Java!](https://github.com/TEgor1212/cicd-java-app) | [cicd-java-app](https://github.com/TEgor1212/cicd-java-app) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/hello_java.md) | [run](https://github.com/TEgor1212/cicd-java-app/actions/runs/50705734862) | success |
| 9 | [CI — Pipeline CI на Rust в GitHub Actions 1 (дубль)](https://github.com/TEgor1212/cicd-rust-app) | [cicd-rust-app](https://github.com/TEgor1212/cicd-rust-app) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/Rust_CI_1.md) | [run](https://github.com/TEgor1212/cicd-rust-app/actions/runs/50705715720) | success (то же решение, что №5) |
| 10 | [CI/CD — Rust CLI с публикацией в GHCR](https://github.com/TEgor1212/cicd-rust-ghcr) | [cicd-rust-ghcr](https://github.com/TEgor1212/cicd-rust-ghcr) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/CI_CD_Rust.md) | [run](https://github.com/TEgor1212/cicd-rust-ghcr/actions/runs/50705741008) · [GHCR](https://github.com/users/TEgor1212/packages/container/package/cicd-rust-ghcr) | success |
| 11 | [CI/CD — Go CLI с публикацией в GHCR](https://github.com/TEgor1212/cicd-go-ghcr) | [cicd-go-ghcr](https://github.com/TEgor1212/cicd-go-ghcr) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/CI_CD_Go.md) | [run](https://github.com/TEgor1212/cicd-go-ghcr/actions/runs/50710429263) · [GHCR](https://github.com/users/TEgor1212/packages/container/package/cicd-go-ghcr) | success |
| 12 | [CI/CD — Go CLI с публикацией бинарников в GitHub Releases](https://github.com/TEgor1212/cicd-go-binaries) | [cicd-go-binaries](https://github.com/TEgor1212/cicd-go-binaries) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/Go_bin.md) | [run](https://github.com/TEgor1212/cicd-go-binaries/actions/runs/50710431018) · [release v1.0.0](https://github.com/TEgor1212/cicd-go-binaries/releases/tag/v1.0.0) | success |
| 13 | [CI/CD — Python+PyInstaller CLI с публикацией бинарников в GitHub Releases](https://github.com/TEgor1212/cicd-python-pyinstaller) | [cicd-python-pyinstaller](https://github.com/TEgor1212/cicd-python-pyinstaller) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/Python_PyInstaller_bin.md) | [run](https://github.com/TEgor1212/cicd-python-pyinstaller/actions/runs/50710439281) · [release v1.0.0](https://github.com/TEgor1212/cicd-python-pyinstaller/releases/tag/v1.0.0) | success |
| 14 | [CI/CD — C#/.NET CLI с публикацией бинарников в GitHub Releases](https://github.com/TEgor1212/cicd-dotnet-binaries) | [cicd-dotnet-binaries](https://github.com/TEgor1212/cicd-dotnet-binaries) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/Dotnet.md) | [run](https://github.com/TEgor1212/cicd-dotnet-binaries/actions/runs/50710446891) · [release v1.0.0](https://github.com/TEgor1212/cicd-dotnet-binaries/releases/tag/v1.0.0) | success |
| 15 | [CI/CD — Go GUI с публикацией бинарников в GitHub Releases](https://github.com/TEgor1212/cicd-go-gui) | [cicd-go-gui](https://github.com/TEgor1212/cicd-go-gui) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/CD_Go_GUI.md) | [run](https://github.com/TEgor1212/cicd-go-gui/actions/runs/50710455161) · [release v1.0.0](https://github.com/TEgor1212/cicd-go-gui/releases/tag/v1.0.0) | success |
| 16 | [CI/CD — Hex Loader (Go GUI) с публикацией бинарников в GitHub Releases](https://github.com/TEgor1212/cicd-hex-loader) | [cicd-hex-loader](https://github.com/TEgor1212/cicd-hex-loader) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/HexLoader.md) | [run](https://github.com/TEgor1212/cicd-hex-loader/actions/runs/50710464118) · [release v1.0.0](https://github.com/TEgor1212/cicd-hex-loader/releases/tag/v1.0.0) | success |
| 17 | [CI/CD — Arduino Manager GUI (Go/Fyne) с публикацией бинарников в GitHub Releases](https://github.com/TEgor1212/cicd-arduino-manager) | [cicd-arduino-manager](https://github.com/TEgor1212/cicd-arduino-manager) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/ArduinoManager.md) | [run](https://github.com/TEgor1212/cicd-arduino-manager/actions/runs/50710471255) · [release v1.0.0](https://github.com/TEgor1212/cicd-arduino-manager/releases/tag/v1.0.0) | success |
| 18 | [CI/CD (Deploy) — статический сайт на GitHub Pages](https://github.com/TEgor1212/cicd-static-pages) | [cicd-static-pages](https://github.com/TEgor1212/cicd-static-pages) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/CI_CD_static_site_Deploy.md) | [run](https://github.com/TEgor1212/cicd-static-pages/actions/runs/50709139195) · [сайт](https://tegor1212.github.io/cicd-static-pages/) | success |
| 19 | [CI/CD (Deploy) — CI/CD на GitHub Pages (React/Vite)](https://github.com/TEgor1212/cicd-hello-pages) | [cicd-hello-pages](https://github.com/TEgor1212/cicd-hello-pages) · [условие](https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/CI_Deploy_GitHub_Pages.md) | [run](https://github.com/TEgor1212/cicd-hello-pages/actions/runs/50709157606) · [сайт](https://tegor1212.github.io/cicd-hello-pages/) | success |

## Примечание
- Для заданий, где нужен реальный Actions run, используются отдельные публичные репозитории `TEgor1212/cicd-*` / `my-first-cicd`.
- Все 19 пунктов списка преподавателя оформлены для аккаунта `TEgor1212`: у каждого есть репозиторий-решение и прямая ссылка на реальный Actions run (для релизных — также release, для Pages — опубликованный сайт).
- Примечание: создание части репозиториев временно блокировалось secondary rate limit GitHub; после снятия лимита репозитории были созданы/запушены, workflows успешно выполнены.
- GitHub Pages-задания 18–19 выполнены: сайты задеплоены и доступны по ссылкам в таблице.

## 📸 Скриншоты (GitHub Actions / Releases / Pages)

- [Pages: Static site](evidence/pages-static.png)
- [Pages: React SPA](evidence/pages-spa.png)
- [Actions: Hex Loader](evidence/actions-hexloader.png)
- [Actions: Arduino Manager](evidence/actions-arduino.png)
- [Releases: Hex Loader](evidence/releases.png)
- [GHCR: контейнеры](evidence/ghcr.png)
