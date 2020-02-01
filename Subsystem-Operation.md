A Subsystem Operation is a small condition that you define in a command or subsystem that tells another subsystem when it is allowed to operate. To create a new operation you can do the following:
```Java
// Use a constant here to name your operation (optional)
private static final String OPERATION_NAME = "operationName";
YourSubsystem yourSubsystem = YourSubsystem.getInstance();
SubsystemOperation operation = yourSubsystem.getOperationManager().createOperation(OPERATION_NAME, SubsystemOperation.State.ALWAYS, false);
```

The arguments used to create the operation are as follows:  
`OPERATION_NAME`: This doesn't have to be a constant, but it's basically just a name for debugging.  
`SubsystemOperation.State.ALWAYS`: This represents when the operation is _applicable_. There are a couple of pre-made states, such as ALWAYS, TELEOP, AUTO, and TELEOP_AND_AUTO; which all are only active during the defined periods.  
`false`: The initial state of the operation.

When you want to update an operation, just use
```Java
operation.setEnabled([true / false]);
```
And it is automatically registered within the manager.