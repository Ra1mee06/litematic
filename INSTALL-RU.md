# Настройка GitHub Actions для Litematica

## Что делает workflow

После добавления `.github/workflows/build-hmod.yml` GitHub Actions:

1. проверяет, что `horizon-mod.toml` привязан к точному Horizon commit `6e25c2bfd71b9ac1e628ab952be742cf0156eab7`;
2. проверяет, что `pick` и `context_outline` существуют в `game_raycast.rs` именно этого коммита;
3. упаковывает исходники в flat-layout `.hmod`;
4. загружает `.hmod` и `BUILD-INFO.txt` в Actions Artifacts.

Запустить вручную: GitHub → Actions → Build Litematica HMOD → Run workflow.

## Важно про native .hmod

Это исходный пакет нативного мода, а не готовая Windows DLL. Horizon хранит исходники в `.hmod` и компилирует их локально своим toolchain на компьютере игрока. Для модов, меняющих код игры через `[[native.mixin]]`, официальный `cargo horizon-mod build` не заменяет сборку Horizon Launcher; используется launcher native-build.

## Установка

Скачай `litematica-0.29.2-h7.hmod` из артефактов Actions и добавь его через раздел «Моды» Horizon либо в `horizon-native-mods` выбранного экземпляра. Затем запусти сборку модов в лаунчере.

Совпадение pin `6e25c2bfd71b9ac1e628ab952be742cf0156eab7` предназначен для пользовательской Horizon Custom build, соответствующей commit `6e25c2...`. Более ранний pin `0632bb...` в h6 вызвал рассинхронизацию SDK. Если установленная игра была заменена на другую сборку, pin нужно сверить с её точным commit.
