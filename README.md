# Unlock Relics (Kronos mod)

Force all 30 Cursed-mode relics **unlocked** or **locked** in the
**Choose Relics** screen.

## Console switch
Open the console with the `~` key:

```
set unlock_relics 1    # unlock all 30 relics
set unlock_relics 0    # lock all 30 relics
```

**Until you run one of those, the mod does nothing** current relics stay exactly
as your save has them (e.g. if you've earned 5 of 30, you keep seeing 5). It
only overrides while `unlock_relics` is set to `1` or `0`.

## How it works
It runs after the menus load and wraps the game's PROGRESSION "owned" query for
the 30 Cursed relic loot ids, answering from the `unlock_relics` dvar only when
that dvar is set.

## Credits
Author: J.C
