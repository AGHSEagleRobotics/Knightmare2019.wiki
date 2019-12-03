# Drive Train Controls
## Drive Train
* The drive train uses a dual controller system in which there is a primary and a secondary controller. The primary controller has precedence.
    * The primary controller has the ability to take over control if desired.
    * The primary controller also is able to determine power levels of all controllers.
    * The secondary controller is limited by the primary controller, in motion and in power speed.
* The drive train uses a curvature system in which the drive train is controlled by one joystick. 
1. The speed is controlled by the y axis and influences the x axis of the Robot.
1. The rotation of the Robot is determined by the x axis and influences the z axis.
1. If the rotation is to an extreme then the method using quick turn is activated, in which both of the sides of wheels are influencing the rotation.

## Ball intake/eject 
* 
## Dashboard
### Indicators
* Create booleans that get converted to Strings, printed on the dashboard ( System.out.println() ) and the drive train changes those variables to indicate change.
### Layout
* The left joystick determines the curvature system.
    * The speed is determined by the y axis.
    * The rotation is determined by the x axis.
* The start button determines enables the robot.
* The down D Pad on the primary controller will enable and disable the secondary controller (Kill Switch).
* The D Pad controls the power levels of the secondary controller.