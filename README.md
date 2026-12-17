# Cheng Chen

Ph.D. student in Computer Engineering at Purdue University, advised by [Prof. Saurabh Bagchi](https://www.saurabhbagchi.us/). My research focuses on semantic scene understanding for autonomous driving.

[Website](https://chengchen2020.github.io/) · [Email](mailto:chen4384@purdue.edu) · [LinkedIn](https://www.linkedin.com/in/chengc98/)

## Research Interests

My research focuses on semantic scene understanding for autonomous driving, spanning collaborative 3D semantic occupancy perception, BEV map segmentation, lane topology reasoning, and 4D world modeling for forecasting and planning. I develop structured scene representations and efficient inference methods using Gaussian-based modeling, generative priors, and knowledge distillation.

## Education

- **Purdue University**, West Lafayette, IN — Ph.D. in Computer Engineering, Aug 2022 - Dec 2027 (expected). GPA: 4.0/4.0. Advisor: [Prof. Saurabh Bagchi](https://www.saurabhbagchi.us/).
- **New York University**, Brooklyn, NY — M.Sc. in Computer Engineering, Sep 2020 - May 2022. GPA: 4.0/4.0.
- **Nanjing University**, Nanjing, China — B.Sc. in Computer Science, Elite Program, Sep 2016 - Jun 2020. GPA: 4.38/5.0; rank: 5/29.
- **University of California, Berkeley**, CA — Exchange student in Electrical Engineering and Computer Science, Jan 2019 - May 2019. GPA: 3.9/4.0.

## Selected Publications

**EvoWorld: Evolving Gaussians for 4D Occupancy Forecasting and Motion Planning**<br>
**Cheng Chen**, Hao Huang, Saurabh Bagchi. ICLR 2027.

**Vision-Only Gaussian Splatting for Collaborative Semantic Occupancy Prediction**<br>
**Cheng Chen**, Hao Huang, Saurabh Bagchi. AAAI 2026 **(Oral)**. [arXiv](https://arxiv.org/abs/2508.10936) · [Code](https://github.com/ChengChen2020/VOGS-CP)

**AD-VRAN: DRL-Based Adaptive Deployment of Virtualized RAN in an Open Telco Edge Cloud**<br>
Yuan-Yao Lou, **Cheng Chen**, Ying-Hui Huang, Mung Chiang, Kwang Taik Kim. IEEE Journal on Selected Areas in Communications (JSAC), 2026. [Paper](https://ieeexplore.ieee.org/document/11488363)

**Manifold Adversarial Learning for Cross-Domain 3D Shape Representation**<br>
Hao Huang, **Cheng Chen**, Yi Fang. ECCV 2022. [Paper](https://link.springer.com/chapter/10.1007/978-3-031-19809-0_16)

**Non-Rigid Multiple Point Set Registration Using Latent Gaussian Mixture**<br>
Hao Huang, **Cheng Chen**, Yi Fang. ICIP 2022. [Paper](https://ieeexplore.ieee.org/document/9897166)

## Industry Experience

### Perception Ph.D. Intern · Waymo

**Mountain View, CA · May 2026 - Aug 2026**

Mentors: [Xianghao Xu](https://xxh43.github.io/), [Kyle Zhang](https://www.linkedin.com/in/kyleghz/), [Shiyu Song](https://scholar.google.com/citations?user=1VZ6vXwAAAAJ&hl=en).

Proposed a camera-only BEV segmentation framework that transfers autoregressive map priors through expanding-horizon feature distillation, achieving state-of-the-art performance on nuScenes and Argoverse 2 while running at over **11 FPS**.

## Research Experience

### Research Assistant · Purdue University

**[Dependable Computing Systems Laboratory](https://engineering.purdue.edu/dcsl/) · Aug 2022 - Present**

Mentors: [Saurabh Bagchi](https://www.saurabhbagchi.us/), [Kwang Taik Kim](https://kimkt.com/), [Hao Huang](https://scholar.google.com/citations?user=SsZ7BooAAAAJ&hl=en).

**4D world modeling.** Proposed EvoWorld, a continuous occupancy world model that represents dynamic scenes using interpretable, evolving 4D Gaussian primitives. It enables queries at arbitrary timestamps without sequential decoding over fixed future steps. Developed a unified end-to-end framework that combines primitive-based scene evolution with ego-motion reasoning.

**Collaborative perception.** Proposed the first vision-only framework using sparse 3D semantic Gaussian splatting for multi-vehicle perception. Designed neighborhood-based cross-agent attention to fuse Gaussian primitives, removing duplicates and suppressing noise. Achieved mIoU gains of **8.42 points** over the single-agent baseline and **3.28 points** over CoHFF on Semantic-OPV2V.

**Lane topology.** Developed a model to reconstruct lane graphs from camera images. The model uses predicted endpoints to locate lane centerlines, then infers which lanes connect and in which direction.

**Edge inference.** Introduced a deadline-driven, energy-efficient ensemble inference framework for heterogeneous edge devices. Built a six-device NVIDIA Jetson testbed with ZeroMQ and message quantization. Improved accuracy by up to **4.06%** and reduced energy waste by over **60%** under strict deadline guarantees.

### Research Assistant · New York University

**[Multimedia and Visual Computing Lab](https://yifang.org/group.html) · May 2021 - May 2022**

Mentors: [Yi Fang](https://engineering.nyu.edu/faculty/yi-fang), [Hao Huang](https://scholar.google.com/citations?user=SsZ7BooAAAAJ&hl=en).

Proposed a 3D point cloud representation method for domain generalization. Unified geometric transformations on a Lie group manifold using geodesic distance. Integrated adaptive memory to retain effective adversarial samples, improving robustness in transfer.

## Teaching and Mentoring

**Teaching Assistant, ECE Senior Design · Purdue University · 2025 - 2026.** Mentored four senior design teams, providing structured feedback on journals and assignments. Supported all teams with PCB verification, software debugging, and overall project guidance.

**Teaching Assistant, Electrical Engineering Fundamentals · Purdue University · Summer 2025.** Led recitation sessions on core problem sets and held office hours to address students' questions.

**Undergraduate Research Mentor · Purdue University · 2024.** Mentored Ana Milena Espinosa Jiménez through UREP-C and SURF on smart factory experiments and the latency and accuracy of classification models on edge devices.

**Teaching Assistant, Deep Learning · New York University · Spring 2022.** Designed mini-projects and developed auto-grading scripts to streamline evaluation.

## Academic Service

**Conference reviewer:** CVPR, NeurIPS, ICLR, AAAI, KDD, ICIP, IEEE VNC.

**Journal reviewer:** IEEE Journal on Selected Areas in Communications, IEEE Networking Letters.

## Selected Honors

- **The Honor Society of Phi Kappa Phi**, Purdue University, 2025.
- **Best M.S. Academic Achievement**, New York University, 2022.
- **Graduate School of Engineering Scholarship**, New York University, 2020.

## Contact

[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:chen4384@purdue.edu) [![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?logo=linkedin-white&logoColor=fff)](https://www.linkedin.com/in/chengc98/) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://www.instagram.com/ccjuliusss/)
