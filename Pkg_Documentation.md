Env Setup
---

Simulation
```bash
$ ./baxter.sh sim
$ roslaunch baxter_gazebo baxter_empty_world.launch
$ roslaunch jsk_2014_picking_challenge empty_kiva.launch # baxter + kiva
$ roslaunch jsk_2014_picking_challenge item_test.launch # baxter + kiva + items
```

Real
```bash
$ sudo ntpdate baxter.jsk.imi.i.u-tokyo.ac.jp
$ ./baxter.sh
$ source `rospack find jsk_tools`/src/bashrc.ros
$ rossetip
```

Create Motion
---

```bash
# Move left arm
# topic: /semi/move_left_arm_server
$ rosrun jsk_2014_picking_challenge move_left_arm_server.py

$ rosrun jsk_2014_picking_challenge test_move_left_arm_client.py # test for move_left_arm_server.py
$ # Move right arm
$ rosrun jsk_2014_picking_challenge move_right_arm_server.py # /semi/move_right_arm_server
$ rosrun jsk_2014_picking_challenge test_move_right_arm_client.py # test for move_right_arm_server.py
```

Archives
---

```bash
$ # Move arms (topic)
$ rosrun jsk_2014_picking_challenge move_left_arm_listener.py # /semi/move_left_arm_chatter
$ rosrun jsk_2014_picking_challenge test_move_left_arm_talker.py # test for move_left_arm_listener.py
$ rosrun jsk_2014_picking_challenge move_right_arm_listener.py # /semi/move_right_arm_chatter
$ rosrun jsk_2014_picking_challenge test_move_right_arm_talker.py # test for move_right_arm_listener.py
```