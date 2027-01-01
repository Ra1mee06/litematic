# Исправление совместимости Litematica с Horizon — 1 января 2027 г.

## Что исправлено

В исходном проекте `horizon-litematica` версии `0.29.2-h4` две native-mixin-точки были привязаны к прежнему пути методов `Game`:

- `horizon_client::game::Game<'_>::pick`
- `horizon_client::game::Game<'_>::context_outline`

В исходниках Horizon, соответствующих коммиту `6e25c2bfd71b9ac1e628ab952be742cf0156eab7`, эти методы находятся в модуле `game_raycast` (`crates/horizon-client/src/game/loop_split/game_raycast.rs`). Папка `loop_split` помечена `.game-area`, поэтому она не входит в итоговый путь модуля. Корректные цели миксинов:

- `horizon_client::game::game_raycast::Game<'_>::pick`
- `horizon_client::game::game_raycast::Game<'_>::context_outline`

Сами функции `Game::pick` и `Game::context_outline` в этом коммите присутствуют. Поэтому исправление перенаправляет миксины на их новое местоположение, не отключая выбор блока, raycast или расчёт формы контура.

## Версии и привязки

- Minecraft/Horizon game: `26.4.1`
- Horizon source commit: `6e25c2bfd71b9ac1e628ab952be742cf0156eab7`
- horizon-mixins: `4b21053b491513f3991272cca1898e39889de06c` (оставлен без изменения)
- Версия исправления: `0.29.2-h7`

Коммит `6e25c2...` датирован `2027-01-01 12:18:06Z`; он соответствует пользовательской `Horizon Custom build`, установленной около `12:39:34Z` по предыдущему журналу. Сам установленный бинарный файл не содержит в присланном build.log читаемого SHA, поэтому это обоснованная привязка на основании времени и предыдущих сведений о сборке, но не независимая криптографическая проверка. Более ранний commit `0632bb...` относится к Nightly 2027-01-01 (утренней сборке) и не должен подставляться вместо `6e25c2...` для этой custom-сборки.

## Что проверено

- Исходник Horizon на указанном commit содержит `Game::pick` и `Game::context_outline` в `game_raycast.rs`.
- Модуль `loop_split` содержит `.game-area`, поэтому правильный Rust module path включает `game_raycast`, но не `loop_split`.
- В manifest обновлены обе соответствующие точки mixin.
- TOML manifest проверен парсером.

## Что ещё не проверено

В этой среде отсутствуют Rust/Cargo и локальный Horizon SDK для указанной сборки. Поэтому native-мод не был скомпилирован, `.hmod` не был собран и работа в самой игре не подтверждена. Финальную проверку следует выполнить штатной командой Horizon Launcher:

```powershell
horizon-launcher native-build path/to/horizon-litematica --trust-native-code
```

После сборки в журнале native build нужно убедиться, что строки для `outline_pick` и `outline_shape` больше не сообщают `E_MIXIN_TARGET_MISSING`, а build summary показывает успешно применённые mixins. Если сборка установлена из другого commit, сначала замените значение `native.horizon` на точный commit этой игры и проверьте targets по её SDK — не подменяйте commit произвольным номером версии.


## Исправление ошибки pin в h6

В версии `0.29.2-h6` значение `native.horizon` было ошибочно заменено с `6e25c2...` на более ранний `0632bb...`. Из-за рассинхронизации исходников и SDK сборка лаунчера завершалась шестью ошибками в автоматически сгенерированном `horizon_patched/src/lib.rs` (`BlockRegistry`, поля `random` и `submission`). В `0.29.2-h7` возвращён pin `6e25c2bfd71b9ac1e628ab952be742cf0156eab7`; код Litematica и цели двух raycast-mixin сохранены. Workflow проверяет точный commit и существование `pick`/`context_outline`, но не выполняет полную локальную компиляцию Horizon Launcher. Успех компиляции и запуск в игре пока требуют проверки на установленной custom-сборке.
