# Save a ROS1 TF trajectory for SLAM evaluation

Record a transform from your running SLAM system as a TUM trajectory, then
plot it with [evo](https://github.com/MichaelGrupp/evo). The recorder writes
`./test.txt` in the directory where you start the node. **Use a fresh
directory for each run:** opening that filename again replaces its contents.

![Point-LIO trajectory from the example](src/image/tra-point-lio-1.png)

## Choose your frames

The default lookup returns the pose of `/aft_mapped` in `/camera_init`.
Inspect your TF tree first:

```bash
rosrun rqt_tf_tree rqt_tf_tree
```

![Example ROS transform tree](tftree.png)

If your robot publishes a different pair, edit **both** `waitForTransform`
and `lookupTransform` in [trajectorysave.cpp](src/src/trajectorysave.cpp)
before building. For example, use `/map` as the target and `/base_link` as
the source to record the base in the map frame. These names are in the
source code, not launch parameters.

## Build

The original example targets Ubuntu 18.04 or 20.04 with ROS Melodic or
Noetic ([ROS installation](http://wiki.ros.org/ROS/Installation)). Use a
ROS1 shell with catkin, TF and Eigen available. After cloning this repository
and selecting your frames, run from the checkout root:

```bash
catkin_make
source devel/setup.bash
```

## Record and plot

With your SLAM system running and the transform available, use the sourced
shell above. Start the recorder in a new directory and stop it with Ctrl+C
after motion has been recorded.

```bash
run_dir="$(mktemp -d)" && cd "$run_dir" && rosrun test_pkg save_traj_as_tum
```

In that same directory, inspect the rows before plotting. The temporary
directory is for a quick check; retain any run you need in durable storage.

```bash
head -n 3 test.txt
evo_traj tum test.txt -p
```

Each successful lookup writes `timestamp tx ty tz qx qy qz qw`. The node
polls the latest TF at a target of 20 Hz. Repeated timestamps are possible;
plotting a trajectory is not an accuracy evaluation.

## Point-LIO example

For the original [Point-LIO](https://github.com/hku-mars/Point-LIO) example,
use the default frame pair. Start the following in a separate shell with
Point-LIO configured:

```bash
roslaunch point_lio mapping_avia.launch
```

Start the recorder as above, then play a compatible bag in a third shell:

```bash
rosbag play yourbag.bag
```

If the output is empty, confirm the frame pair exists during playback and
check the recorder's terminal for transform errors.
