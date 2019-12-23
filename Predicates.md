# Predicates

Predicates are actions that shape a Blocksworld [World](https://github.com/zenith391/BWTools/wiki/World-Storage).
And this is the list of known predicates. They are numerous and count for a lot. Thus this page is very big.
Each block starts with a `Meta.Stop` predicate for unknown reason.

## Block Predicates
### Block.Create
This takes as first and only argument a block type (which includes Cube, Cylinder, ...)

### Block.MoveTo
Unacessible from user. Used to init transforms. (because Block.Create takes only one argument)
Arguments are `x`, `y` and `z`

### Block.RotateTo
Unacessible from user. Used to init transforms. (because Block.Create takes only one argument)
Arguments are `x`, `y` and `z`

### Block.ScaleTo
Unacessible from user. Used to init transforms. (because Block.Create takes only one argument)
Arguments are `x`, `y` and `z`

### Block.TextureTo
Takes in argument `Texture name` and `Normal`.
Normal is Vector3 which might contain normal data. Usually set to [0,0,0].
It might also have a third optional argument named `Submesh index`, it is used to both init
block's texture, and to set a new one.

### Block.PaintTo
Take one argument, named `Paint name`, it is a name and not an identifier.
It can be any of the color Blocksworld support, like Beige, Black, Red, etc.
It might have a second optional argument, like `Block.TextureTo`, named `Submesh index`, it is used to both init
block's color, and to set a new one.

### Block.Group
Undocumented

### Block.SetFog
Only information known about it is that it takes 2 integers and one `Paint name`
`Paint name` is now known to be the color of the fog.
*Suggestion*: The first interger is the near variable of the fog. And the second one is the far variable.
This set at which distance the fog appear and at what distance it disappear.

### Block.PaintSkyTo
Undocumented  
*Suggestion*: PaintSkyTo might be referring to the Master Block's function in which if you drop colors, it'd change the sky

### Block.IsPickup
Condition, is block picked up

### Block.CustomTag
Undocumented

### Block.InCameraFrustum
Undocumented

## Miscelanous Predicates

### Error
Errored Predicate, ignored by the block.

### Button
Ignored by the block.

### Control
Ignored by the block.

### Radar
Ignored by the block.

### Key
Ignored by the block.

### Hand
Ignored by the block.

### TileOverlay
Ignored by the block.

### UI
Ignored by the block.

## Meta Predicates

### Meta.GameOver
Script Label is `Finish` and arguments are `Message, Duration[, SFX]`

Message can be any string value and `Duration` defaults to 0,
`SFX` is currently unused, would have been used to set a specific sound for the game over.

### Meta.GameWin
Takes same arguments and have same use as `Meta.GameOver`

### Meta.GameLose
Takes same arguments and have same use as `Meta.GameOver`

### Meta.Then
The Does script that cannot be removed in Blocksworld.
Takes no argument

### Meta.Wait
Delay the script execution during 0.25 seconds

### Meta.WaitTime
Named "Wait" on blocksworld. Delay the script execution for the time specified by first argument (as seconds, so floating point).

### Meta.RandomWaitTime
Delay the script execution for a random amount of time between 0s and first argument (as seconds, so floating point).

### Meta.StopScriptsModelForTime
Named "Sleep" on blocksworld. First argument is sleep time and defaults to 1 second.

### Meta.StopScriptsBlock
Also known as "Shut Off" (only for the block)

### Meta.StopScriptsModel
Mostly known as "Shut Off" (for all the model)

### Meta.Stop
Undocumented
*Suggestion*: Do not execute the current line of script next time.

### Meta.LockInput
Undocumented

### Meta.HideTileRow
Undocumented
*Suggestion*: Hides the next [tile row](https://github.com/zenith391/BWTools/wiki/World-Storage#tile-row)

### Meta.HideNextTile
Undocumented
*Suggestion*: Hides the next [tile](https://github.com/zenith391/BWTools/wiki/World-Storage#tile)

### Meta.TileRowHint
Undocumented

### Meta.TestSensor
Undocumented

### Meta.TestAction
Undocumented

### Meta.TestObjective
Undocumented

### Meta.Negate
Undocumented

### Meta.NegateModifier
Undocumented

## Position (Tag) Predicates
### Position.Position
Sets the tag of the block to first argument.

### Position.IsWithin
Is within tag (first argument)

## Variables.GlobalBooleanVariableEquals
Undocumented

## Variables.GlobalIntegerVariableEquals
Undocumented

## Variables.RandomizeGlobalIntegerVariable
Undocumented

## Variables.IncrementIntegerVariable
Undocumented

## Gauge UI Predicates
Gauge UI is a non-production ready block that isn't available normally, however in *Second Server* it is available, to everyone, permitting tests.

### GaugeUI.Fraction
Undocumented

### GaugeUI.Increment
Increments the counter by 1. Both `Increment` and `Decrement` in game.

### GaugeUI.EqualsMax
Sets the value to the maximum value.

### GaugeUI.ValueCondition
Undocumented

## Object Counter UI Predicates
Object Counter UI is a non-production ready block that isn't available normally, however in *Second Server* it is available, to everyone, permitting tests.

### ObjectCounterUI.Decrement
Undocumented

### ObjectCounterUI.Equals
Undocumented

### ObjectCounterUI.EqualsMax
Undocumented

### ObjectCounterUI.ValueCondition
Undocumented

## Counter UI Predicates

### CounterUI.EqualsMin
Undocumented

### CounterUI.EqualsMax
Undocumented

### CounterUI.Equals
Undocumented

### CounterUI.Increment
Undocumented

### CounterUI.AnimateScore
Undocumented

### CounterUI.ScoreMultiplier
Undocumented

### CounterUI.GlobalScoreMultiplier
Undocumented

### CounterUI.Randomize
Undocumented

### CounterUI.ValueCondition
Undocumented

## Timer UI Predicates

### TimerUI.EqualsMax
Undocumented

### TimerUI.Start
Undocumented

### TimerUI.Pause
Undocumented

### TimerUI.PauseUI
Undocumented

### TimerUI.Wait
Undocumented

### TimerUI.ValueCondition
Undocumented

### TimerUI.Equals
Undocumented

### TimerUI.Increment
Undocumented

### Model.Create
Undocumented

### Motor.Step
Motor Step Left/Right. The only argument is a number.
If the number is positive, then it will step by `number` degrees to the right.
If the number is negative, it will step by it to the left.
