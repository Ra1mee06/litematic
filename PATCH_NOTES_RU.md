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
- Версия этого патча: `0.29.2-h5`

Коммит `6e25c2...` выбран по состоянию официального репозитория Horizon на момент установки сборки из журнала лаунчера от `2027-01-01 12:39:34Z` — сборка опубликована в локальную установку в `12:40:06Z`. Сам журнал не печатает commit SHA установленного бинарного файла, поэтому совпадение с пользовательской `Horizon Custom build` следует считать обоснованной привязкой, но не криптографически подтверждённым фактом. Для native-мода Horizon требует точное совпадение `native.horizon` с commit установленной игры.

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
