---
name: Adaptive Chunk Threshold
tools: [VLA, LeRobot, SmolVLA, SO-100, Python]
# image: https://zixinyenu.github.io/assets/me499/0_profile.gif
description: Designed the Adaptive Chunk Threshold algorithm to enhance the performance of the SmolVLA model for a specific task - picking up a moving object on a miniature conveyor belt.
---



# Adaptive Chunk Threshold: A New Approach to Improve VLA Model Performance
<br>



<p class="text-center">
{% include elements/button.html link="https://google.com" text="GitHub" %}
</p>



### Video demo
<!-- {% include elements/video.html id="yf98pt72DS0" %} -->
<br>


-------------------------------------------------------------------------
### Motivation
When configuring the robot client for a Vision-Language-Aciton (VLA) model, there are two parameters that have critical influence on the model's performance: actions per chunk and chunk size threshold. They jointly determine how many actions in current action chunk will be executed, and how early the observation state will be sent to the policy server for the next inference. Executing more actions than what is needed may lead to unwanted robot behaviors, while executing too less may lead to jerky behaviors resulting from discontinuities between chunks. Sending the observation state too late can reduce the model's responsiveness to new information, while sending too early can increase the likelihood of mode-jumping.

Intuitively, choosing these two parameters adaptively could improve robotic manipulation ability. However, VLA models demand fixed chunk length at inference time. Therefore, chunk size threshold becomes the focus in the newly proposed adaptive algorithm.
<br>


-------------------------------------------------------------------------
### Overview
This project analyzes that the action chunk threshold is important for robot manipulation tasks. Adaptive Chunk Threshold, an algorithm that exploits optical flow magnitude as the cue to adaptively select action chunk threshold. It aligns with intuition that a larger number of actions in a chunk should be kept when the observation state is changing smoothly, while a smaller number of actions in a chunk should be kept when the observation state is changing rapidly. As a result, a good balance between reactivity and consistency has been achieved, which is indicated by the improved success rates for picking up an object moving in different velocities.
<br>


-------------------------------------------------------------------------
### Architecture
<img src="{{ site.url }}{{ site.baseurl }}/assets/final_project/architecture.png"/>
<br>


-------------------------------------------------------------------------
### Methodology

**1. Workspace Setup**
<br> The workspace consists of:
- One SO-100 follower arm and one SO-100 leader arm
- One miniature convey belt
- One red cube to be picked up
- Two context camera (one on the top and one in the front): These Realsense cameras are placed to capture the environment and objects around the robot.
- One wrist camera: This OpenCV camera is placed on the wrist of the robot arm. It helps with fine-grained manipulation tasks, so that the robot can see if it’s holding an object correctly.
<img src="{{ site.url }}{{ site.baseurl }}/assets/final_project/workspace.png"/>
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
Before running the algorithm, there are 4 parameters that need to be given:
- Minimum threshold `min`: The action chunk threshold to ensure a minimum percentage of an action chunk can be executed.
- Maximum threshold `max`: The action chunk threshold to ensure no more than a maximum percentage of an action chunk can be executed.
- Actions per chunk `actions_per_chunk`: The number of actions in a single action chunk.
- Optical Flow Period `fre`: The number of frames played between two calculations of optical flow magnitude

Suppose at time `t`, the ratio between optical flow magnitude at this moment and optical flow magnitude at last moment is:

<img src="{{ site.url }}{{ site.baseurl }}/assets/final_project/ratio.png"/>

The clipped action chunk threshold computed for this moment is:

<img src="{{ site.url }}{{ site.baseurl }}/assets/final_project/clipped_function.png"/>
<br>

**5. Assessment on the Effectiveness of the Adaptive Chunk Threshold**
<br>
The improvement brought by Adaptive Chunk Threshold is assessed under four cases:
- The conveyor belt operates at 3.69 cm/s: A case in the fine-tuning dataset
- The conveyor belt operates at 4.59 cm/s: A case in the fine-tuning dataset
- The conveyor belt operates at 5.49 cm/s: A case in the fine-tuning dataset
- The conveyor belt operates at 7.55 cm/s: A case NOT in the fine-tuning dataset

Adaptive Chunk Threshold is proven to improve the success rate in every cases.
<br>

*** Without using Adaptive Chunk Threshold ***
When Adaptive Chunk Threshold is not used, a search for the best combination of the two critical parameters `actions_per_chunk` and `chunk_size_threshold` leads to the optimal success rate.

The best combination is found by trying different combinations. The results of the 3.69 cm/s case is reported in the following grid map as an example:
<img src="{{ site.url }}{{ site.baseurl }}/assets/final_project/grid_map_0369.png"/>

When the conveyor belt is moving at 3.69 cm/s, 15 actions per chunk and a chunk size threshold of 0.50 leads to the best success rate 0.67. The optimal combinations for other cases can be found using the same manner. They are reported as follows:
<img src="{{ site.url }}{{ site.baseurl }}/assets/final_project/without_act.png"/>

*** Using Adaptive Chunk Threshold ***
When Adaptive Chunk Theshold is used, the algorithm will select `chunk_size_threshold` automatically. The other parameters are:
- Minimum threshold `min`: 0.40
- Maximum threshold `max`: 0.60
- Actions per chunk `actions_per_chunk`: 50
- Optical Flow Period `fre`: 6

The success rates are reported as follows:
<img src="{{ site.url }}{{ site.baseurl }}/assets/final_project/with_act.png"/>
<br>


-------------------------------------------------------------------------
### Future Scope 
1. Synthesis of Information From Multiple Cameras: In this project, only the video frame from the context camera on the top is used for optical flow magnitude calculation, while the context camera in the front and the wrist camera are left. Future work can focus on developing a paradigm to synthesize information from multiple video streams.
2. Test Adaptive Chunk Threshold for Other Dynamical Tasks: In this project, only one dynamical task has been investigated: picking up an moving object on a miniature conveyor belt. This is just a narrow case, and other tasks should be involved to provide a better assessment on the proposed algorithm.


-------------------------------------------------------------------------
### Citations
1. Yuanchang Liang, Xiaobo Wang. Adaptive Action Chunking at Inference-time for Vision-Language-Action Models. CVPR, 2026. [Paper](https://arxiv.org/abs/2604.04161)
