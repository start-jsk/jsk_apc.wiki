System Diagram
---
https://docs.google.com/presentation/d/1GzXaNuXzJF_OUnuTSdu-CJ9CljfHD8_SApEdvVJtE2g/edit#slide=id.p

Env Setup
---

### Simulation Env
```bash
$ ./baxter.sh sim
$ roslaunch baxter_gazebo baxter_empty_world.launch # baxter only
$ roslaunch jsk_2014_picking_challenge empty_kiva.launch # baxter + kiva
$ roslaunch jsk_2014_picking_challenge item_test.launch # baxter + kiva + items
```

### Real Env
```bash
$ sudo ntpdate baxter.jsk.imi.i.u-tokyo.ac.jp
$ source `rospack find jsk_tools`/src/bashrc.ros
$ rossetrobot baxter.jsk.imi.i.u-tokyo.ac.jp  # or ./baxter.sh
$ rossetip
```

Create Motion
---

### Move left arm
topic: /semi/move_left_arm_server  
msg: geometry_msgs/PoseStamped  
node: move_left_arm_server  
test scripts: test_move_left_arm_client.py  
__function__: Change Baxter left arm to requested pose.  
```bash
$ rosrun jsk_2014_picking_challenge move_left_arm_server.py
```

### Move right arm
service: /semi/move_right_arm_server   
msg: geometry_msgs/PoseStamped  
node: move_left_arm_server  
test scripts: test_move_right_arm_client.py  
__function__: Change Baxter right arm to requested pose.  
```bash
$ rosrun jsk_2014_picking_challenge move_right_arm_server.py
```

Get Robot Status
---
node: get_arm_status  
__function__: Get Baxter arms joint angles & endpoint position.
```bash
$ rosrun jsk_2014_picking_challenge get_arm_status.py
```

Archives
---

### Move left arm
topic: /semi/move_left_arm_chatter  
msg: geometry_msgs/PoseStamped  
node: move_left_arm_listener  
test scripts: test_move_left_arm_listener.py  
__function__: Change Baxter left arm to requested pose.
```bash
$ rosrun jsk_2014_picking_challenge move_left_arm_listener.py
```

### Move right arm
topic: /semi/move_right_arm_chatter  
msg: geometry_msgs/PoseStamped  
node: move_right_arm_listener  
test scripts: test_move_right_arm_listener.py  
__function__: Change Baxter right arm to requested pose.  
```bash
$ rosrun jsk_2014_picking_challenge test_move_right_arm_talker.py
```