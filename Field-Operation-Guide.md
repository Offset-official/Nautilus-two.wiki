<html><head></head><body>
<h1>Top Side Computing Manual</h1>
<p>This guide provides detailed operational instructions for running and managing the Autonomous Underwater Vehicle (AUV) system using the <strong>top side laptop</strong>. In the current configuration, all nodes except inference nodes are deployed on the AUV.</p>
<hr>
<h2>Prerequisites</h2>
<p>Ensure the following prerequisites are completed on the <strong>top side laptop</strong>:</p>
<ul>
<li>
<p>Static IP address set to <code>192.168.2.1/24</code></p>
</li>
<li>
<p>IP routing to Jetson Nano via Raspberry Pi configured</p>
</li>
<li>
<p>FastDDS configuration completed</p>
</li>
<li>
<p><code>auv_ws</code> workspace built with <code>auv_interfaces</code> sourced</p>
</li>
</ul>
<hr>
<h2>Network Configuration</h2>
<h3>IP Routing</h3>
<p>Run the following command on the <strong>top side laptop</strong>:</p>
<pre><code class="language-bash">sudo ip route add 192.168.2.4 via 192.168.2.2
</code></pre>
<h3>FastDDS Configuration</h3>
<p>On the <strong>top side laptop</strong>, add the following to each terminal session:</p>
<pre><code class="language-bash">export ROS_DISCOVERY_SERVER=192.168.2.2:11811
export FASTRTPS_DEFAULT_PROFILES_FILE=~/auv_ws/src/auv_ros2/super_client_configuration_file.xml

ros2 daemon stop &amp;&amp; ros2 daemon start
</code></pre>
<hr>
<h2>AUV Software Stack Overview</h2>
<h3>Raspberry Pi (Navigator)</h3>

Package | Description
-- | --
auv_bringup | Launch files
auv_controller | Control node
auv_interfaces | Custom messages, services, actions
auv_manipulators | Arm actuation package
auv_mav_utils | MAVLink utility nodes


<hr>
<h2>Raspberry Pi Operation</h2>
<h3>SSH Access</h3>
<pre><code class="language-bash">ssh pi@192.168.2.2
</code></pre>
<p>Default password: <code>raspberry</code></p>
<h3>Docker Container</h3>
<p>Start the container:</p>
<pre><code class="language-bash">docker run --rm --network host --name pi-ros-main -it \
  --mount type=bind,src=/home/pi/trees,dst=/trees \
  ghcr.io/offset-official/pi-ros-full
</code></pre>
<p>If a container is already running:</p>
<pre><code class="language-bash">docker container rm --force pi-ros-main
</code></pre>
<ul>
<li>
<p>The container starts with a <code>tmux</code> session and automatically runs <code>pi.launch.py</code> in the first window.</p>
</li>
<li>
<p>Access the first window using <code>Ctrl + b</code>, then press <code>0</code>.</p>
</li>
</ul>
<p>Refer to <code>docker/README.md</code> for more information.</p>
<h3>Code Editing and Rebuilding</h3>
<p>All code resides in the <code>/auv_ws</code> directory.</p>
<p>To rebuild packages:</p>
<pre><code class="language-bash">cd /auv_ws
colcon build
</code></pre>
<p>To source the workspace:</p>
<pre><code class="language-bash">source /auv_ws/install/setup.bash
</code></pre>
<hr>
<h2>Jetson Nano Operation</h2>
<h3>SSH Access</h3>
<pre><code class="language-bash">ssh nano@192.168.2.4
</code></pre>
<p>Default password: <code>nano</code></p>
<h3>Docker Container</h3>
<p>Start the container:</p>
<pre><code class="language-bash">sudo docker run --rm --network host --name nano-ros-main -it \
  --device=/dev/ttyACM0 \
  --device=/dev/video0 \
  --device=/dev/video2 \
  ghcr.io/offset-official/nano-ros-full
</code></pre>
<p>If a container is already running:</p>
<pre><code class="language-bash">sudo docker container rm --force nano-ros-main
</code></pre>
<ul>
<li>
<p>A <code>tmux</code> session will launch with <code>nano.launch.py</code> running in the first window.</p>
</li>
<li>
<p>Access with <code>Ctrl + b</code>, then press <code>0</code>.</p>
</li>
</ul>
<p>Refer to <code>docker/README.md</code> for details.</p>
<h3>Code Editing and Rebuilding</h3>
<p>Code is located in <code>/auv_ws</code>.</p>
<p>To rebuild:</p>
<pre><code class="language-bash">cd /auv_ws
colcon build
</code></pre>
<p>To source:</p>
<pre><code class="language-bash">source /auv_ws/install/setup.bash
</code></pre>
<h3>ML Inference</h3>
<p>Run the inference container:</p>
<pre><code class="language-bash">docker run --rm -it --network host --runtime nvidia \
  -v /home/nano/models:/models \
  --name jetson-ml-final \
  jetson-ml-final:latest
</code></pre>
<p>In a different <code>tmux</code> window inside the ROS container:</p>
<pre><code class="language-bash">ros2 launch auv_bringup qualify_inference_launch.py
</code></pre>
<hr>
<h2>Top Side Laptop Operation</h2>
<p>The top side laptop is responsible for sending commands and monitoring the AUV.</p>
<hr>
<h3>Base Controller</h3>
<p>To issue movement commands:</p>
<pre><code class="language-bash">ros2 run auv_controller control_cmd_cli
</code></pre>
<p>To check pressure sensor output:</p>
<pre><code class="language-bash">ros2 topic echo /current_depth
</code></pre>
<p>To send a depth action (example: descend to -0.3 meters):</p>
<pre><code class="language-bash">ros2 action send_goal /depth_descent auv_interfaces/action/DepthDescent \
  '{target_depth: -0.3}' --feedback
</code></pre>
<p>To manually arm thrusters:</p>
<pre><code class="language-bash">ros2 service call /mavros/cmd/arming mavros_msgs/srv/CommandBool "{value: true}"
</code></pre>
<hr>
<h3>MAV Utilities</h3>
<p>To run heading test with custom parameters:</p>
<pre><code class="language-bash">ros2 run auv_mav_utils heading_test --ros-args \
  -p target_depth:=-0.8 \
  -p linear_speed:=1.5 \
  -p enable_angle_correction:=false \
  -p movement_duration:=15.0
</code></pre>
<p>To calibrate the depth sensor:</p>
<pre><code class="language-bash">ros2 service call /calibrate_depth_sensor std_srvs/srv/Trigger
</code></pre>
<hr>
<h3>Arm Controller</h3>
<p>To actuate the dropper:</p>
<pre><code class="language-bash">ros2 service call /dropper_trigger auv_interfaces/srv/DropperTrigger "{enable: true}"
</code></pre>
<hr>
<h3>Viewing Camera Feed</h3>
<p>Use <code>rqt_image_view</code>:</p>
<pre><code class="language-bash">ros2 run rqt_image_view rqt_image_view
</code></pre>
<p>Select the desired camera topic from the GUI.</p>
<hr>
<h3>Diagnostics</h3>
<p>To change LED color (example: white):</p>
<pre><code class="language-bash">ros2 service call /set_color auv_interfaces/srv/SetColor "{color: '#ffffff'}"
</code></pre>
<p>To turn off LEDs:</p>
<pre><code class="language-bash">ros2 service call /set_color auv_interfaces/srv/SetColor "{color: 'off'}"
</code></pre>
<hr>
<h3>Communication</h3>
<p>To run the full communication sequence:</p>
<pre><code class="language-bash">ros2 action send_goal /read_comm_sequence auv_interfaces/action/ReadCommSequence {} --feedback
</code></pre>
<hr>
<h3>Experiments</h3>
<p>To run experiment nodes, for example the <code>qualify</code> experiment:</p>
<pre><code class="language-bash">ros2 run auv_experiments qualify
</code></pre>
</body></html>