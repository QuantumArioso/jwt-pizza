# Curiosity Report: ROS 2 Integration Tests Using `launch_testing` and `launch_pytest`

## Background

I am part of BYU's Mars Rover competition team. I work with other students (mostly engineers) to create a "Mars Rover" robot that will score us a lot of points in the University Rover Challenge in June. For this project, we use ROS 2 ("Robot Operating System", although it is not actually an OS) to allow for communication within our rover. One of the problems we have in this project is in testing our systems because there are about 40 students on the team who all want to test different things, but only one rover to support our tests. As a CS student, I focus on the software for the project. While ultimately everything needs to be tested on the actual rover, I have wondered if we can set up efficient automated systems like we have learned about in this class to be able to test the software off of the rover itself. I am familiar with `pytest` for small projects from my days as a CS 111 TA, but I wondered if there was a Python tool that would work specifically with ROS systems. We do not currently have plans for automated tests in our code, but I would like to spend time researching and experimenting with this to see if I should suggest it for my team.

My research led me to two related packages: `launch_testing` and `launch_pytest`, two packages developed to create integration tests for ROS 2 nodes.

## Research and Current State of the Art

I began my research by asking the LLM in the MasteryLS what I could research that would be relevant to QA/DevOps with ROS 2. It told me about `launch_testing` to write integration tests so I decided to research that in the [ROS 2 documentation](https://docs.ros.org/en/lyrical/About-ROS.html).

`launch_testing` was developed by Open Robotics as a framework to write integration tests for ROS 2. `launch_testing` is a standalone tool that easily integrates with a ROS project. It provides access to exit codes, ROS messages, and stdout and stderr of processes, among other things, which are essentail for creating integration tests for ROS. However, it lacks features such as filtering test cases by name and other integration with pytest, so `launch_pytest` was created.

`launch_pytest` claims to be "a really simple pytest plugin leveraging pytest fixtures to manage a launch service lifetime easily" ([source](https://docs.ros.org/en/humble/p/launch_pytest/index.html)). It uses `launch_pytest.fixture` decorators to create the tests.

Most of my research involved following tutorials and experimenting with the packages, which is detailed in the [Experimentation](#Experimentation) section.

`launch_testing` and `launch_pytest` are very specific packages used for integration testing with ROS nodes, so they are really only used within robotics and for this purpose. Therefore, they are limited to these functions. They are maintained in the [ros2/launch repo](https://github.com/ros2/launch), which is kept up-to-date. Like ROS, these packages are open-source.


## Experimentation

### `launch_testing`

`launch_testing` helps launch the ROS nodes that need testing and validate the messages between them. I followed [this tutorial](https://docs.ros.org/en/lyrical/Developer-Tools/Debugging/Testing/Integration.html) to set up a basic test.

#### Installing ROS 2 and `pytest`

The computer I used already contains a Docker container and the code for our Mars Rover project using ROS 2 installed on it. For this tutorial, I used ROS Humble on Linux. You can install ROS [here](https://docs.ros.org/en/lyrical/Get-Started/Installation.html). You also want to configure your environment with the instructions [here](https://docs.ros.org/en/lyrical/Get-Started/Configuring-ROS2-Environment.html).

You should also install `pytest`, version 8 (not 9).

#### Test nodes with `turtlesim`

Since the tutorial uses files in the `turtlesim` package, which I have not used before, I first followed [this tutorial](https://docs.ros.org/en/lyrical/ROS-Framework/nodes/Working-with-nodes/Launching-Multiple-Nodes/Launching-Multiple-Nodes.html) to ensure it would work for me. All I had to do was enter the command `ros2 launch turtlesim multisim.launch.py` into my terminal, and it created the two turtle windows. I considered this a success.

#### Write and Run `launch_testing` tests

I followed Steps 1.1-1.3.1 in the [tutorial](https://docs.ros.org/en/lyrical/Developer-Tools/Debugging/Testing/Integration.html) to create a basic topic subscription test. However, my test failed and I had to figure out my errors with the help of CoPilot. The final code is this:

```py
import math
import threading
import unittest
from typing import Any

import launch
import launch_ros.actions
import launch_testing
import launch_testing.actions
import launch_testing.markers
import pytest
from geometry_msgs.msg import Twist
from launch_testing_ros import WaitForTopics
from rclpy.node import Node
from rclpy.publisher import PublisherEventCallbacks
from turtlesim.msg import Pose

@pytest.mark.launch_test
@launch_testing.markers.keep_alive
def generate_test_description() -> launch.LaunchDescription:
    """Create the launch description for turtlesim integration tests.

    Returns:
        launch.LaunchDescription: Launch actions that start turtlesim and
            signal when tests can begin.
    """
    return launch.LaunchDescription(
        [
            # Node under test: turtlesim_node
            launch_ros.actions.Node(
                package="turtlesim",
                namespace="",
                executable="turtlesim_node",
                name="turtle1",
                output="screen",
            ),
            launch_testing.actions.ReadyToTest(),
        ]
    )


class TestTurtleSimWithWaitForTopics(unittest.TestCase):
    def test_publishes_pose_with_wait_for_topics(self) -> None:
        """Verify pose messages are received for turtlesim."""
        with WaitForTopics([("turtle1/pose", Pose)], timeout=15.0) as waiter:
            assert waiter.topics_received() == {"turtle1/pose"}
            assert len(waiter.received_messages("turtle1/pose")) >= 1
```

I then did the triggered action test to verify my nodes respond properly when they are used. After editing the tutorial code to get it to work for me, here are the current contents of my test file:

```py
import math
import time
import unittest

import launch
import launch_ros.actions
import launch_testing
import launch_testing.actions
import launch_testing.markers
import pytest
from geometry_msgs.msg import Twist
from launch_testing_ros import WaitForTopics
import rclpy
from rclpy.node import Node
from turtlesim.msg import Pose

def trigger_publish_twist(node: Node, linear_x: float, angular_z: float) -> None:
    """Publish Twist commands to trigger turtlesim pose updates.

    Args:
        node: rclpy node used to create and reuse the cmd_vel publisher.
        linear_x: Linear x velocity in m/s
        angular_z: Angular z velocity in rad/s

    Returns:
        None: Publishes messages as a side effect.
    """
    matched_event = threading.Event()

    def on_subscriber_matched(info: Any) -> None:
        if info.current_count > 0:
            matched_event.set()

    if hasattr(node, "cmd_vel_publisher"):
        node.destroy_publisher(node.cmd_vel_publisher)

    node.cmd_vel_publisher = node.create_publisher(
        Twist,
        "turtle1/cmd_vel",
        10,
        event_callbacks=PublisherEventCallbacks(matched=on_subscriber_matched),
    )

    if not matched_event.wait(timeout=5.0):
        raise RuntimeError("Timed out waiting for turtlesim cmd_vel subscriber")

    # Publish a Twist message to move the turtle
    msg = Twist()
    msg.linear.x = float(linear_x)
    msg.angular.z = float(angular_z)
    node.cmd_vel_publisher.publish(msg)

@pytest.mark.launch_test
@launch_testing.markers.keep_alive
def generate_test_description() -> launch.LaunchDescription:
    """Create the launch description for turtlesim integration tests.

    Returns:
        launch.LaunchDescription: Launch actions that start turtlesim and
            signal when tests can begin.
    """
    return launch.LaunchDescription(
        [
            # Node under test: turtlesim_node
            launch_ros.actions.Node(
                package="turtlesim",
                namespace="",
                executable="turtlesim_node",
                name="turtle1",
                output="screen",
            ),
            launch_testing.actions.ReadyToTest(),
        ]
    )


class TestTurtleSimWithWaitForTopics(unittest.TestCase):
    def test_publishes_pose_with_wait_for_topics(self) -> None:
        """Verify pose messages are received for turtlesim."""
        with WaitForTopics([("turtle1/pose", Pose)], timeout=15.0) as waiter:
            assert waiter.topics_received() == {"turtle1/pose"}
            assert len(waiter.received_messages("turtle1/pose")) >= 1

    def test_moves_with_triggered_twist(self) -> None:
        """Verify turtle motion after triggering Twist publication."""
        rclpy.init()
        node = Node("turtlesim_test_publisher")
        publisher = node.create_publisher(Twist, "turtle1/cmd_vel", 10)
        msg = Twist()
        msg.linear.x = 10.0
        msg.angular.z = 2 * math.pi

        try:
            deadline = time.monotonic() + 15.0
            while publisher.get_subscription_count() == 0 and time.monotonic() < deadline:
                time.sleep(0.1)
            assert publisher.get_subscription_count() > 0, "turtlesim did not subscribe to cmd_vel"

            publisher.publish(msg)
            with WaitForTopics([("turtle1/pose", Pose)], timeout=15.0) as waiter:
                assert waiter.topics_received() == {"turtle1/pose"}
                poses = waiter.received_messages("turtle1/pose")
                assert len(poses) >= 1
                assert any(
                    math.isclose(p.linear_velocity, 10.0, rel_tol=1e-2)
                    and math.isclose(p.angular_velocity, 2 * math.pi, rel_tol=1e-2)
                    for p in poses
                ), "turtlesim pose did not reflect the published cmd_vel"
        finally:
            node.destroy_node()
            rclpy.shutdown()
```

Finally, I added this test to my file to ensure the nodes exited cleanly:

```py
# Post-shutdown tests
@launch_testing.post_shutdown_test()
class TestTurtleSimShutdown(unittest.TestCase):
    def test_exit_codes(self, proc_info):
        """Check if the processes exited normally."""
        launch_testing.asserts.assertExitCodes(proc_info)
```

### `launch_pytest`

#### Install

`sudo apt install ros-humble-launch-pytest`

Also, I found I had to use pytest version 7.4.4 to get the tests to work.

#### Basic Tests

I unfortunately did not find a `launch_pytest` tutorial like I did for `launch_testing`. I referenced the package README [here](https://index.ros.org/p/launch_pytest/) to create some basic tests.

This was my first very simple test to print hello_world:

```py
import launch
import launch_pytest
import pytest


@pytest.fixture
def hello_world_proc():
    """Launch a process whose output can be checked by the test."""
    return launch.actions.ExecuteProcess(
        cmd=["echo", "hello_world"],
        shell=True,
        cached_output=True,
    )


@launch_pytest.fixture
def launch_description(hello_world_proc):
    """Launch a simple process to print 'hello_world'."""
    return launch.LaunchDescription([
        hello_world_proc,
        # A ReadyToTest action is appended automatically when omitted.
    ])


@pytest.mark.launch(fixture=launch_description)
def test_1(hello_world_proc, launch_context):
    """Verify the launched process printed the expected output."""
    from launch_pytest.tools import process

    process.assert_output_sync(
        launch_context,
        hello_world_proc,
        lambda output: assert_output(output),
        timeout=5.0,
    )


def assert_output(output):
    assert output.splitlines() == ["hello_world"]
```

I then decided to recreate the turlesim tests from the `launch_testing` tutorial with `launch_pytest` (with assistance from CoPilot):

```py
import math
import threading
import time

import launch
import launch_pytest
import launch_ros.actions
import pytest
from geometry_msgs.msg import Twist
import rclpy
from rclpy.executors import SingleThreadedExecutor
from rclpy.node import Node
from turtlesim.msg import Pose


@launch_pytest.fixture
def launch_description():
    """Start turtlesim for each marked test."""
    return launch.LaunchDescription([
        launch_ros.actions.Node(
            package="turtlesim",
            executable="turtlesim_node",
            name="turtle1",
            output="screen",
        ),
        launch_pytest.actions.ReadyToTest(),
    ])


@pytest.mark.launch(fixture=launch_description)
def test_publishes_pose_with_wait_for_topics():
    """Verify turtlesim publishes pose messages."""
    rclpy.init()
    node = Node("turtlesim_pose_test")
    received_pose = threading.Event()
    subscription = node.create_subscription(
        Pose,
        "turtle1/pose",
        lambda _msg: received_pose.set(),
        10,
    )
    executor = SingleThreadedExecutor()
    executor.add_node(node)
    spin_thread = threading.Thread(target=executor.spin, daemon=True)

    try:
        spin_thread.start()
        assert received_pose.wait(timeout=15.0), "No turtlesim pose message received"
    finally:
        executor.shutdown()
        spin_thread.join(timeout=2.0)
        node.destroy_subscription(subscription)
        node.destroy_node()
        rclpy.shutdown()


@pytest.mark.launch(fixture=launch_description)
def test_moves_with_triggered_twist():
    """Verify turtlesim reports the velocity from a published Twist."""
    rclpy.init()
    node = Node("turtlesim_test_publisher")
    publisher = node.create_publisher(Twist, "turtle1/cmd_vel", 10)
    motion_received = threading.Event()
    msg = Twist()
    msg.linear.x = 2.0
    msg.angular.z = 1.0
    subscription = node.create_subscription(
        Pose,
        "turtle1/pose",
        lambda pose: motion_received.set()
        if math.isclose(pose.linear_velocity, msg.linear.x, rel_tol=1e-2)
        and math.isclose(pose.angular_velocity, msg.angular.z, rel_tol=1e-2)
        else None,
        10,
    )
    executor = SingleThreadedExecutor()
    executor.add_node(node)
    spin_thread = threading.Thread(target=executor.spin, daemon=True)

    try:
        spin_thread.start()
        deadline = time.monotonic() + 15.0
        while publisher.get_subscription_count() == 0 and time.monotonic() < deadline:
            time.sleep(0.1)
        assert publisher.get_subscription_count() > 0, "turtlesim did not subscribe to cmd_vel"

        deadline = time.monotonic() + 15.0
        while not motion_received.is_set() and time.monotonic() < deadline:
            publisher.publish(msg)
            motion_received.wait(timeout=0.1)
        assert motion_received.is_set(), "turtlesim pose did not reflect the published cmd_vel"
    finally:
        executor.shutdown()
        spin_thread.join(timeout=2.0)
        node.destroy_subscription(subscription)
        node.destroy_publisher(publisher)
        node.destroy_node()
        rclpy.shutdown()
```

## Conclusions

These packages, like they promised, did in fact allow me to create integration tests for ROS nodes. `launch_testing` gave me more errors when running than `launch_pytest` did. That was likely because the tutorial was a bit out of date, so I had to figure out the correct imports. However, the tests using `launch_pytest` ended up requiring more code to create.

From my experimentation, I prefer the `launch_pytest` package because although it required more code, it gives me more flexibility to include other pytests which I already am familiar with. I could run tests individually and get more helpful error messages. If I wanted to add this into my project, I would choose `launch_pytest` for its flexibility.

Unfortunately, it was more challenging to create these tests than I thought it would be. Our Mars Rover repository has been contributed to for multiple years by many students. Considering our limitations in time and skill level, along with the immense complexity of our project, I do not think it would be feasible to develop rigorous automated tests for our system. I assume this is why it has not be done before. However, it is nice to know that these tools exist, and if I was starting a project from scratch I would use them to create automated tests.