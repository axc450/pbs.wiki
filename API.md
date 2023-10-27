# Actions

### `ability` / `use`
Uses a pet ability.  
The ability must be available (ie on the ability bar and not on cooldown).

**Selectors**: `Name`, `ID`, `Position`  
**Examples**: `ability(Moonfire)`, `use(595)`, `ability(#3)`

### `change`
Switches out the current pet.  
The pet to switch to must be alive and not the current pet.

**Selectors**: `Name`, `ID`, `Position`, `next`  
**Examples**: `change(Chrominius)`, `change(1152)`, `change(#2)`, `change(next)`

### `catch`
Attempts to catch the enemy pet.

**Selectors**:  
**Examples**: `catch`

### `quit`
Forfeits the current battle.

**Selectors**:  
**Examples**: `quit`

### `standby`
Passes your current turn.

**Selectors**:  
**Examples**: `standby`

### `test`
Prints a message to the chat window.  
This is useful why trying to debug a broken script.  
The script will end when a `test` action is encountered if the following setting is enabled: "Stop script on 'test' action"

**Selectors**:  
**Examples**: `test(Hello world!)`

# Targets

### `self` / `ally`
One of your current pets.

**Selectors**: `Name`, `ID`, `Position` (defaults to current pet if not given)   
**Examples**: `self`, `ally(Chrominius)`, `self(1152)`, `ally(#2)`

### `enemy`
One of the enemy pets.

**Selectors**: `Name`, `ID`, `Position` (defaults to current pet if not given)   
**Examples**: `enemy`, `enemy(Chrominius)`, `enemy(1152)`, `enemy(#2)`

# Abilities

### `ability.usable`
If an ability is usable (ie not on cooldown).

**Return**: `bool`  
**Examples**: `self.ability(Moonfire).usable`

### `ability.duration`
The remaining cooldown for an ability.

**Return**: `value`  
**Examples**: `self.ability(Moonfire).duration`

### `ability.strong`
If the ability is strong against the current enemy pet.

**Return**: `bool`  
**Examples**: `self.ability(Moonfire).strong`

### `ability.weak`
If the ability is weak against the current enemy pet.

**Return**: `bool`  
**Examples**: `self.ability(Moonfire).weak`

### `ability.type`
The type of an ability.

**Return**: `value`  
**Examples**: `self.ability(Moonfire).type`

# Auras

### `aura.exists`
If an aura is currently active.

**Return**: `bool`  
**Examples**: `self.aura(Dodge).exists`

### `aura.duration`
The remaining rounds of an active aura.

**Return**: `value`  
**Examples**: `self.aura(Dodge).duration`

# Pets

### `hp`
A pets current HP.

**Return**: `value`  
**Examples**: `self.hp`

### `hpp`
A pets current HP (for use in comparisons).

**Return**: `value`  
**Examples**: `self.hpp`

### `hp.full`
If a pet has full hp.

**Return**: `bool`  
**Examples**: `self.hp.full`

### `hp.can_be_exploded` (or `hp.can_explode`)
If the damage from the opponent pet self-destructing would kill the given pet.

**Return**: `bool`  
**Examples**: `enemy.hp.can_be_exploded` (will the `enemy` pet die if the `self` pet explodes?) or `self.hp.can_be_exploded` (will the `self` pet die if the `enemy` pet explodes?)  
**Note**: You will likely always want to use `use(explosion) [ enemy.hp.can_be_exploded ]`. Old scripts will be using `enemy.hp.can_explode` which is equivalent, but should be avoided due to being harder to understand.

### `hp.high`
If the pets hp is higher than the opponents.

**Return**: `bool`  
**Examples**: `self.hp.high`

### `hp.low`
If the pets hp is lower than the opponents.

**Return**: `bool`  
**Examples**: `self.hp.high`

### `hp.diff`
The current pet's HP minus the current other pet HP.

**Return**: `value`  
**Examples**: `self.hp.diff > 300` (self has 300 more hp than enemy, e.g. self at 450 and enemy at 149 hp), `enemy.hp.diff > 300` (enemy has 300 more hp than own, e.g. enemy at 450 hp and self at 149 hp)

### `hpp.diff`
The current pet's HP percentage minus the current other pet HP percentage.

**Return**: `value`  
**Examples**: `self.hpp.diff > 30` (self hp percentage is 30 points more hp percentage than enemy, e.g. self at 10% and enemy at 41%), `enemy.hpp.diff > 30` (enemy hp percentage is 30 points more hp percentage than self e.g. enemy at 10% and self at 41%)
### `id`
The pets id.

**Return**: `value`  
**Examples**: `self.id`

### `level`
The pets level.

**Return**: `value`  
**Examples**: `self.level`

### `level.max`
If the pet is at max level (25).

**Return**: `value`  
**Examples**: `self.level.max`

### `power`
The pets power.

**Return**: `value`  
**Examples**: `self.power`

### `quality`
The pets quality.

**Return**: `value`  
**Examples**: `self.quality`

### `type`
The pets family.

**Return**: `value`  
**Examples**: `self.type`

### `speed`
The pets speed.

**Return**: `value`  
**Examples**: `self.speed`

### `speed.fast`
If the pets speed is higher than the opponents.

**Return**: `bool`  
**Examples**: `self.speed.fast`

### `speed.slow`
If the pets speed is lower than the opponents.

**Return**: `bool`  
**Examples**: `self.speed.slow`

### `collected`
If the pet is in your collection.

**Return:** `bool`  
**Examples:** `enemy.collected`, `enemy(#2).collected`, `enemy(Chrominius).collected`

### `collected.count`
The number of pets in your collection

**Return:** `value`  
**Examples:** `enemy.collected.count`, `enemy(#2).collected.count`, `enemy(Chrominius).collected.count < 3`

### `collected.max`
The maximum number of pets you could have in your collection.
Currently returns `1` if the pet is a companion, or `3` if the pet is wild.

**Return:**`value`  
**Examples:** `self.collected.max`, `enemy(#2).collected.max = 3`

# Status

### `active`
If the pet is currently active.

**Return**: `bool`  
**Examples**: `self.active`

### `dead`
If the pet is currently dead.

**Return**: `bool`  
**Examples**: `self.dead`

### `exists`
If the pet exists in the battle.

**Return**: `bool`  
**Examples**: `self.exists`

### `is`
If the pet matches a selector.

**Return**: `bool`  
**Selectors**: `Name`, `ID`, `Position`  
**Examples**: `self.is(Chrominius)`, `self.is(1152)`, `self.is(#2)`

### `played`
If the pet has been played.

**Return**: `bool`  
**Examples**: `self.played`

### `trap`
If the trap is usable (or potentially usable if enemy hp is low enough).

**Return:** `bool`
**Examples:** `catch [trap & enemy.hpp < 35]`

# Battle

### `weather.exists` (or `weather`)
If a weather effect is currently active.

**Selectors**: `Name`, `ID`  
**Return**: `bool`  
**Examples**: `weather(Moonlight:596).exists` or `weather(Moonlight:596)`

### `weather.duration`
The number of turns remaining for a weather effect.

**Return**: `value`  
**Examples**: `weather(Moonlight).duration`

### `round`
The current round.

**Return**: `value`  
**Examples**: `round`

# Operations

### `!`
Negation.

**Type**: `Unary`  
**Examples**: `!enemy.hp.full`

### `=`
Equality.

**Type**: `Binary`  
**Examples**: `self.level = 15`

### `!=`
Inequality.

**Type**: `Binary`  
**Examples**: `self.level != 15`

### `>`
Greater than.

**Type**: `Binary`  
**Examples**: `self.level > 15`

### `>=`
Greater than or equal to.

**Type**: `Binary`  
**Examples**: `self.level >= 15`

### `<`
Less than.

**Type**: `Binary`  
**Examples**: `self.level < 15`

### `<=`
Less than or equal to.

**Type**: `Binary`  
**Examples**: `self.level <= 15`

### `~`
Contains.

**Type**: `Binary`  
**Examples**: `weather ~ Mudslide, Scorched Earth, Blizzard`

### `!~`
Does not contain.

**Type**: `Binary`  
**Examples**: `weather !~ Mudslide, Scorched Earth, Blizzard`

### `&`
Logical AND.

**Type**: `Binary`  
**Examples**: `weather = Mudslide & self.level = 15`

# Language

### `--`
Script comment.

**Examples**: `-- Hello World!`

# Families
`1` - Humanoid  
`2` - Dragonkin  
`3` - Flying  
`4` - Undead  
`5` - Critter  
`6` - Magic  
`7` - Elemental  
`8` - Beast  
`9` - Aquatic  
`10` - Mechanical

# Quality
`1` - Poor  
`2` - Common  
`3` - Uncommon  
`4` - Rare