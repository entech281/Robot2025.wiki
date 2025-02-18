# Approaches to coordinated safe motion of pivot and elevator

## 5419

Uses state machines that are separate objects. 
https://github.com/team5419/frc-2024-public/blob/main/src/main/java/frc/robot/subsystems/statemachines/IntakeSequenceStateMachine.java
https://github.com/team5419/frc-2024-public/blob/main/src/main/java/frc/robot/subsystems/statemachines/ArmElevatorStateMachine.java


The subsystems are simple, which include the applicable target positions:
https://github.com/team5419/frc-2024-public/blob/main/src/main/java/frc/robot/subsystems/Elevator.java

there are nearly no commands! all of the commands are simple default commands that set a given positions directly from the operator interface:

`    codriver.povUp().onTrue(Commands.runOnce(mStructure::requestTrap)); // Move elevator to trap`
    `codriver.povDown().onTrue(Commands.runOnce(mStructure::requestStow)); // Stow`
    `codriver.povLeft().onTrue(Commands.runOnce(mStructure::requestSubwoofer)); // Move arm to subwoofer`
    `codriver.povRight(); //! Unbound`

There is a superstructure subsystem that has access to the other subsystems, and calls their methods
https://github.com/team5419/frc-2024-public/blob/main/src/main/java/frc/robot/subsystems/statemachines/Superstructure.java


## 5420 
https://github.com/Team2530/RobotCode2024/blob/main/src/main/java/frc/robot/commands/PrepShooterCommand.java


## Team Sprocket
https://github.com/TeamSprocket/Robot2024/blob/main/src/main/java/frc/robot/commands/superstructure/ScoreAmp.java

This team has commands that essentially do nothing but set states desired, and each of the subsystems have state machines in them:

https://github.com/TeamSprocket/Robot2024/blob/main/src/main/java/frc/robot/subsystems/Elevator.java
https://github.com/TeamSprocket/Robot2024/blob/main/src/main/java/frc/robot/subsystems/Shooter.java