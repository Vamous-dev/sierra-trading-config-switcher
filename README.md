# Trading Config Switcher

A Sierra Chart study (ACSIL) that sets the stop size in ticks for your **next** entry with a shortcut.

- `Alt` + `1`..`9` (main row, not the numpad): stop size in ticks for the next entry
- `Alt` + `0`: back to the stop of the Trade Window
- After the entry is filled, the original Trade Window stop is restored automatically. Without an entry it resets after 120 seconds.
- Quantity and targets stay unchanged.

The modifier key, the tick size per key and the delays can be changed in the study inputs.

## Install

1. Copy `SLTicksShortcut.cpp` to `C:\SierraChart\ACS_Source`.
2. In Sierra Chart, build it with Analysis >> Build Custom Studies DLL.
3. Add the study "Trading Config Switcher" to the chart you trade from.

## Needed

- Attached Orders are on in the Trade Window and the stop is set as an offset.
- `Alt` + `0`..`9` is not assigned to anything else in Global Settings >> Customize Keyboard Shortcuts.

Try it in simulation mode first.
