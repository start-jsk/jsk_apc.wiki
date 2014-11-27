# Env Setup

## Simulation
```bash
$ ./baxter.sh sim
$ roslaunch baxter_gazebo baxter_empty_world.launch
```

## Real
```bash
$ sudo ntpdate baxter.jsk.imi.i.u-tokyo.ac.jp
$ ./baxter.sh
$ source `rospack find jsk_tools`/src/bashrc.ros
$ rossetip
```

# Simulation Env


# Launch files

## gazebo
```bash
$ roslaunch jsk_2014_picking_challenge item_test.launch
$ roslaunch jsk_2014_picking_challenge empty_kiva.launch
```

# Topic (listener & talker model)

# Service (server & client model)

## /semi/move_left_arm_server, /semi/move_right_arm_server
```bash
$ rosrun jsk_2014_picking_challenge move_left_arm_server.py
$ rosrun jsk_2014_picking_challenge test_move_left_arm_client.py
```