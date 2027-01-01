# Настройка GitHub Actions для Litematica

## Что делает workflow

После добавления `.github/workflows/build-hmod.yml` GitHub Actions:

1. проверяет, что `horizon-mod.toml` привязан к Nightly Horizon от 1 января 2027 года;
2. проверяет, что `pick` и `context_outline` существуют в `game_raycast.rs` именно этого коммита;
3. упаковывает исходники в flat-layout `.hmod`;
4. загружает `.hmod` и `BUILD-INFO.txt` в Actions Artifacts.

Запустить вручную: GitHub → Actions → Build Litematica HMOD → Run workflow.

## Важно про native .hmod

Это исходный пакет нативного мода, а не готовая Windows DLL. Horizon хранит исходники в `.hmod` и компилирует их локально своим toolchain на компьютере игрока. Для модов, меняющих код игры через `[[native.mixin]]`, официальный `cargo horizon-mod build` не заменяет сборку Horizon Launcher; используется launcher native-build.

## Установка

Скачай `litematica-0.29.2-h6.hmod` из артефактов Actions и добавь его через раздел «Моды» Horizon либо в `horizon-native-mods` выбранного экземпляра. Затем запусти сборку модов в лаунчере.

Совпадение pin `0632bb989214233e82dcd837950a521c15d97d02` предполагает, что установленная игра — Nightly `2027-01-01 · 0632bb9`. Если у тебя установлен другой/custom commit, этот pin нельзя использовать наугад: его нужно заменить точным commit установленной игры.
