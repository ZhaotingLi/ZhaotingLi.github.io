---
layout: research_example
image: /img/admittance_video_clips.png
image2: /img/filtering_amplifying_robotf.png
---


### Haptic data processing in Human-robot collaborative carrying task
Advisor: Andreea Tulbure, Dr. Firas Abi-Farraj , Robotic Systems Lab, ETH Zurich

In the human-robot collaborative carrying task, it is important to infer human intention using the wrist force sensor. However,  the force readings are very noisy due to the trotting action of ANYMal and the vibration of the arm. The goal of this project is to extract useful information from the noisy data, which can then be used as the force feedback for an underlying control framework.  In this project, the possible solutions to this problem are analyzed. Especially, we propose a learning-based force filtering method which utilizes the filtered-and-amplified robot-side forces as the ground truth. We also design an efficient transformer-based neural network, which is trained under the typical supervised learning framework. 
The experiment results show the promising performance of this method. Moreover, we show that by incorporating the learning-based force filtering, the collaborative admittance control framework becomes less rigid and much smoother during the real robot experiment. 

<video src="{{ site.baseurl }}/video/RSL_collaborative_carrying.mp4"
       controls playsinline preload="metadata"
       aria-label="Human-robot collaborative carrying experiment"
       style="width:100%;height:auto;"></video>

