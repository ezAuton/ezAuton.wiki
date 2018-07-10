# IStopwatch
Stopwatches are used just like a regular stopwatch — to measure the time since an event. The advantage of having an interface for a stopwatch is both simulated versions with hyper-fast time and actual, real stopwatches can be used without an `IAction` knowing.

## Useful Methods
- `read()` read without resetting
- `isInit()` if the stopwatch still needs to be reset
- `resetIfNotInit()` reset the stopwatch if it is not initialize it (hence initializing it)
- `pop()` read and reset
- (`ICopyableStopwatch`) `copy()` creates another copy of the Stopwatch that progresses through time similar to its parent, but is independent of resets from its parent.

## Implementations
- `SimulatedStopwatch(dt)` a simulated stopwatch. This implements `Updateable` so use `update()` to progress `dt` in time.
- `RealStopwatch` a real stopwatch

