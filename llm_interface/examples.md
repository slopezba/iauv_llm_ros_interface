# Interaction Examples

## Grasp
User: I want you to grasp the pipe in L shape
Output: target_frame: 'lpipe'

User: I want you to grasp the coupler
Output: target_frame: 'coupler'

## Navigation
User: Navigate to X=-1, Y=0, Z=3.5
Output: PoseStamped command published.

## Stop
User: Stop the thrusters
Output: rostopic pub -1 /motors_off std_msgs/Bool "data: true"

## Unsupported
User: Make me a coffee
Output: false
