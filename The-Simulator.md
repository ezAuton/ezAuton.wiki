# Simulator

The simulator is a powerful tool which is useful for unit testing. We use the simulator for unit testing, as can be seen in `PPSimulatorTest`. The core of the Simulator is `SimulatorManager`.

## SimulatorManager
### Generating a Stopwatch
When run, the simulator manager updates all generated stopwatches with the simulated time. To grab a stopwatch do:
- `SimulatorManager.getInstance().generateStopwatch();`

### Scheduling `IAction`s
Use `SimulatorManager.getInstance().schedule(IAction action, long millisPeriod)` to schedule an `IAction` to run every `millisPeriod`.

### Running
To run the simulator use `SimulatorManager.getInstance().run(long timeoutMillis)`.

## SimulatedTankRobot
`SimulatedTankRobot` is a simulated version of a tank robot which can be combined with `SimulatorManager`. This class is currently not very stable and current documentation might not be accurate. An example of it being used as seen in `PPSimulatorTest` is 
```Java
private void test(PPWaypoint... waypoints)
{
    PP_PathGenerator pathGenerator = new PP_PathGenerator(waypoints);
    Path path = pathGenerator.generate(0.05);

    PurePursuitMovementStrategy ppMoveStrat = new PurePursuitMovementStrategy(path, 0.1);

    ICopyableStopwatch stopwatch = SimulatorManager.getInstance().generateStopwatch();
    SimulatedTankRobot robot = new SimulatedTankRobot(LATERAL_WHEEL_DIST, WHEEL_SIZE, stopwatch);

    StaticFrictionSimulatedMotor leftMotor = robot.getLeftMotor();
    StaticFrictionSimulatedMotor rightMotor = robot.getRightMotor();

    TankRobotEncoderEncoderEstimator locEstimator = new TankRobotEncoderEncoderEstimator(robot.getLeftMotor(), robot.getRightMotor(), robot);
    locEstimator.reset();

    // Used to update the velocities of left and right motors while also updating the calculations for the location of the robot
    BackgroundAction backgroundAction = new BackgroundAction(locEstimator, leftMotor, rightMotor);

    SimulatorManager.getInstance().schedule(backgroundAction, 1);

    ILookahead lookahead = new LookaheadBounds(1, 5, 2, 10, locEstimator);

    TankRobotTransLocDriveable tankRobotTransLocDriveable = new TankRobotTransLocDriveable(leftMotor, rightMotor, locEstimator, locEstimator, robot);

    PPCommand ppCommand = new PPCommand(ppMoveStrat, locEstimator, lookahead, tankRobotTransLocDriveable);

    // Run the ppCommand and then kill the background task as it is no longer needed
    ActionGroup actionGroup = new ActionGroup(ppCommand, new InstantAction(backgroundAction::kill));

    SimulatorManager.getInstance().schedule(actionGroup, 50);

    // run the simulator with a timeout of 100000 milliseconds (100 seconds)
    SimulatorManager.getInstance().run(100000);

    double leftWheelVelocity = locEstimator.getLeftTranslationalWheelVelocity();
    Assert.assertEquals(0, leftWheelVelocity, 0.2D);

    // The final location after the simulator
    ImmutableVector finalLoc = locEstimator.estimateLocation();

    // If the final loc is approximately equal to the last waypoint
    approxEqual(waypoints[waypoints.length - 1].getLocation(), finalLoc, 0.2);
}
```