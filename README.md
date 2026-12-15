# Agibot G2 Description

This package contains the description files for Agibot Genie G2 humanoid. Source assets are from [GenieSim 3.0 Assets](https://modelscope.cn/datasets/agibot_world/GenieSimAssets). Arm kinematics and end effectors reuse [m6_ccs_description](../../../manipulator/Tianji/m6_ccs_description) (`eef_type_resolver.xacro` + `eefs.xacro`), defaulting to bare arms (`type:=""`, fixed `left_eef` / `right_eef`).

WBC uses `config/ocs2/fixed_base.info` (22 DOF, Pinocchio order body×5 | left×7 | right×7 | head×3). Default mode is body vertical on a fixed base with head gaze (`HM_DUAL_RELATIVE_FIXED_BASE`, `HEAD_GAZE`, excluding head roll `head_joint2`). Chassis steer and wheel joints stay fixed (`chassis_joints_movable:=false`); split-body arm MPC uses `m6_ccs`.

![Agibot G2](.images/agibot_g2.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to agibot_g2_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=agibot_g2
```

| Argument | Description |
|----------|-------------|
| `type:=` *(empty)* | Bare arms with fixed `left_eef` / `right_eef` (default) |
| `type:=rg75` / `ag2f90` / `ag2f90_c` / `ag2f90_c_soft` | Parallel grippers on both arms (`ag2f90` selects AG2F90-D) |
| `type:=linkerhand_o6` / `linkerhand_l6` / `linkerhand_o7` | LinkerHand dexterous hands on both arms |
| `left_type:=` / `right_type:=` | Mixed end effectors (omit `type:=`), e.g. `left_type:=rg75 right_type:=linkerhand_o7` |
| `collider:=simple` / `convex` | Simple collision (default) or convex meshes |
| `chassis_joints_movable:=true` | Unlock chassis steer and drive joints |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=agibot_g2 type:=chassis
```

| `type` | Description |
|--------|-------------|
| `chassis` | Swerve chassis |
| `body` | Torso and head |
| `arms` | Dual arms (`m6_ccs` mount ±0.069 m on Y) |

## 3. Control

* Split-body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=agibot_g2 type:=rg75
```

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=agibot_g2 type:=rg75
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=agibot_g2 type:=ag2f90 hardware:=isaac
```

* Official OCS2 mobile manipulator

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=agibot_g2
```

End-effector arguments from the visualize table apply to these launches as well (add `enable_gripper:=false` to omit tool controllers, or `hardware:=gz` for Gazebo).

## 4. Isaac Navigation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=agibot_g2 map:=warehouse_with_forklifts nav2_profile:=map_only
```
