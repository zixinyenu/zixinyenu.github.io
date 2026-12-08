---
name: Adaptive Chunk Threshold
tools: [VLA, LeRobot, SmolVLA, SO-100, Python]
# image: https://zixinyenu.github.io/assets/me499/0_profile.gif
description: Designed the Adaptive Chunk Threshold algorithm to enhance the performance of the SmolVLA model for a specific task - picking up a moving object on a miniature conveyor belt. Introduced a strategy to tune the parameters of such algorithm efficiently.
---



# Adaptive Chunk Threshold: A New Approach to Improve VLA Model Performance
<br>



<p class="text-center">
{% include elements/button.html link="https://github.com/zixinyenu/winter-project" text="GitHub" %}
</p>



### Video demo
{% include elements/video.html id="yf98pt72DS0" %}
<br>


-------------------------------------------------------------------------
### Motivation
When configuring the robot client for a Vision-Language-Aciton (VLA) model, there are two parameters that have critical influence on the model's performance: actions per chunk and chunk size threshold. They jointly determine how many actions in current action chunk will be executed, and how early the observation state will be sent to the policy server for the next inference. Executing more actions than what is needed may lead to unwanted robot behaviors, while executing too less may lead to jerky behaviors resulting from discontinuities between chunks. Sending the observation state too late can reduce the model's responsiveness to new information, while sending too early can increase the likelihood of mode-jumping.

Intuitively, choosing these two parameters adaptively could improve robotic manipulation ability. However, VLA models demand fixed chunk length at inference time. Therefore, chunk size threshold becomes the focus in the newly proposed adaptive algorithm.
<br>


-------------------------------------------------------------------------
### Overview
This project aims to train a deep reinforcement learning model for TurbleBot 3 to perform navigation 
and obstacle avoidance in a random environment. A training framework based on curriculum learning strategy as well as a training pipeline in simulated environment have been developed to achieve this goal. It is assumed that no priori information about the environment is given to the robot, but only distance, relative bearing and lidar readings are accessible.
<br>


-------------------------------------------------------------------------
### Architecture
* ROS 2: An open-source robotics middleware suite which provides a set of software frameworks for robot software development.
* Gazebo: An open-source 3D robotics simulator.
* Stable Baselines 3: A set of reliable implementations of reinforcement learning algorithms in PyTorch. It is the latest major version of Stable Baselines, which is an improved version of OpenAI Baselines.
* Gymnasium: An API standard for reinforcement learning which helps create custom environment. It is a maintained fork of OpenAI’s Gym library.
<br>


-------------------------------------------------------------------------
### Methodology

**1. Setting-up the Workspace**
<br> The workspace consists of:
- One SO-100 follower arm and one SO-100 leader arm
- One miniature convey belt
- One red cube to be picked up
- Two context camera (one on the top and one in the front): These cameras are placed to capture the environment and objects around the robot.
- One wrist camera: This camera is placed on the wrist of the robot arm. It helps with fine-grained manipulation tasks, so that the robot can see if it’s holding an object correctly.
<img src="{{ site.url }}{{ site.baseurl }}/assets/me499/0_p11.gif"/>
<br>

**2. SmolVLA Fine-tuning**
<br>
In order to enable the SmolVLA to pick up a moving object, the smolvla_base, a pretrained 450M model, needs to be fine-tuned on collected data. The dataset for fine-tuning is collected by leader-follower teleoperation. Six datasets are collected to be merged together later, each corresponds to a different conveyor belt speed:
- 1.60 cm/s
- 2.63 cm/s
- 3.69 cm/s
- 4.59 cm/s
- 5.49 cm/s
- 6.40 cm/s
The conveyor belt speed is measured by using a stopwatch.
<br>

**3. The Correlation Between Joint Velocity and Optical FLow Magnitude**
<br>
The chunk size threshold determines how many actions in the current chunk will be executed / when to send the observation state to the policy server for the next inference. Intuitively, a larger chunk size threshold value provides the robotic manipulation with more reactivity to environment but less consistency between chunks, while a smaller chunk size threshold value leads to more consistency but less reactivity.

Such intuition gives inspiration that an adaptive algorithm can be designed to decide optimal chunk size threshold dynamically by exploiting some quantity that measures the changing rate of the observation state. In the VLA context, the observation state is multiple sources of videos. Therefore, optical flow magnitude is the target.

The graph below indicates there is a correlation between the velocity joint "wirst flex" and optical flow magnitude obtained from two context cameras. The optical flow magnitude is found by calculating [Dense Optical Flow in OpenCV](https://opencv24-python-tutorials.readthedocs.io/en/latest/py_tutorials/py_video/py_lucas_kanade/py_lucas_kanade.html) and taking an average of all the pixels in a frame.
<img src="{{ site.url }}{{ site.baseurl }}/assets/final_project/joint_vel_optical_flow_mag.png"/>
<br>

**4. The Adaptive Chunk Threshold Algorithm**
<br>
Now a high level of randomness is added to the training process. The robot spawning, goal setting and obstacle placing are all random for each episode!
<img src="{{ site.url }}{{ site.baseurl }}/assets/me499/0_p3_map_gen.gif"/>
<br>
* Phase 3.1: The robot can be spawned at anythere within the walls with an random orientation. The goal position can be set at anywhere within the walls as far as it does not collide with an obstalce. The obstalces for each episode have different shapes, positions and orientations. The model is expected to so general that it can handle a wide range of environments.
<img src="{{ site.url }}{{ site.baseurl }}/assets/me499/0_profile.gif"/>
<br>

**5. Assessment on the Effectiveness of the Adaptive Chunk Threshold Algorithm**
<br>
Now a high level of randomness is added to the training process. The robot spawning, goal setting and obstacle placing are all random for each episode!
<img src="{{ site.url }}{{ site.baseurl }}/assets/me499/0_p3_map_gen.gif"/>
<br>
* Phase 3.1: The robot can be spawned at anythere within the walls with an random orientation. The goal position can be set at anywhere within the walls as far as it does not collide with an obstalce. The obstalces for each episode have different shapes, positions and orientations. The model is expected to so general that it can handle a wide range of environments.
<img src="{{ site.url }}{{ site.baseurl }}/assets/me499/0_profile.gif"/>
<br>


-------------------------------------------------------------------------
### Future Scope 
1. Synthesis of Information From Multiple Cameras: In this project, only the video frame from the context camera on the top is used for optical flow magnitude calculation, while the context camera in the front and the wrist camera are left. Future work can focus on developing a paradigm to synthesize information from multiple video streams.
2. Test Adaptive Chunk Threshold for Other Dynamical Tasks: In this project, only one dynamical task has been investigated: picking up an moving object on a miniature conveyor belt. This is just a narrow case, and other tasks should be involved to provide a better assessment on the proposed algorithm.


-------------------------------------------------------------------------
### Citations
1. Yuanchang Liang, Xiaobo Wang. Adaptive Action Chunking at Inference-time for Vision-Language-Action Models. CVPR, 2026. [Paper](https://arxiv.org/abs/2604.04161)
