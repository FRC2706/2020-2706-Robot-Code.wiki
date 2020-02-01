Intake Control is closely tied with Arm and Indexer subsystems, these tasks are considered intake tasks:
* [Vision Assisted Power Cell Pickup](https://github.com/FRC2706/2020-2706-Robot-Code/issues/37)
* [Intake Subsystem](https://github.com/FRC2706/2020-2706-Robot-Code/issues/47)
* [Ground pickup](https://github.com/FRC2706/2020-2706-Robot-Code/issues/4)

## Intake Subsystem
The current intake subsystem works as follows:  
It has a list of named conditions that are either true or false, along with if it applies to Tele-Op, Auto or both.  
On every periodic call, it goes over each condition (ignoring the ones that don't apply to the current match state) and if all of them are true it will spin the intake motor.  

**Defining conditions:**  
To declare a condition, you can use
```Java
IntakeSubsystem intakeSubsystem = IntakeSubsystem.getInstance();
intakeSubsystem.setCondition("buttonPressed", false);
```
Where `buttonPressed` is your condition name. (So make sure it's unique!)  
You'll probably want to put this in your command / subsystem's *constructor* so it is defined before the intake subsystem has a chance to run the first time.  
By default, all conditions apply to both Tele-Op and Autonomous. If you wish your condition to only apply to one or the other you can set it using
```Java
intakeSubsystem.setConditionActive("buttonPressed", IntakeSubsystem.Condition.ONLY_TELEOP);
```
(Valid options: `ONLY_TELEOP`, `ONLY_AUTO` or `BOTH`)

---
**Updating a condition:**  
Updating a condition is the same as creating it, except you replace `false` with either `true` or `false` depending on if your condition is met. For example, in the OperatorIntakeCommand, we start with the condition false (And have it set to Tele-Op only) then when the command starts, we update the condition to true, and when the command exits we update it to false again.