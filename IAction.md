# IAction

Instead of `Command`s, ezAuton uses `IAction`s. These have several advantages, including:
- Are easy for unit testing without a tangible robot
- Have predictable behavior in simulators as are initialized with an `IStopwatch` which may be real or simulated
- Can easily be converted into a WPILib command
- Can easily be converted into a thread which has a period different than the WPILib default of 20ms

## Creating an IAction

This is a basic `IAction`. It has a very similar format to WPILib `Command`.
```Java
// will run 10 times
new IAction()
{

    int counter = 0;

    @Override
    public void init(IStopwatch stopwatch)
    {
        // initialization
    }

    @Override
    public void execute()
    {
        counter++;
        // execution
    }

    @Override
    public boolean isFinished()
    {
        return counter < 10;
    }
}
```

## Subclasses
- `InstantAction` is called once
- `TimedAction` runs for a certain duration (in seconds)
- `BackgroundAction` takes an `Updateable` (such as a location estimator) and runs indefinitely until killed
- `ActionGroup` groups multiple actions. This is comparable to a `CommandGroup`.

## Additional Useful Methods
- `addSubAction(IAction other, boolean bothCompleteForFinish)` allows running another `IAction` in parallel
- `buildWPI()` creates a WPILib `Command` from an `IAction`
- `buildThread(long millisPeriod)` creates a `Thread` which is like a WPILib `Command`, but has a custom period specified in milliseconds.

## Using in a Simulator 
- See Simulator page