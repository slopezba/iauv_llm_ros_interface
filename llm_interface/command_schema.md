# ROS Command Schema

## Grasp Action
Topic:
/yolo_grasp_action/goal

Message type:
cirtesu_grasp_planner/YoloGraspActionGoal

Target objects:
- coupler
- pipe
- lpipe
- tpipe

## Navigation Commands
Topic:
/tp_controller/tasks/auv_configuration/target

Message:
geometry_msgs/PoseStamped

Reference frame:
world_ned

## Safety Command
Topic:
/motors_off

Message:
std_msgs/Bool

## Invalid Instructions
If an instruction cannot be mapped safely, the agent returns:
false
