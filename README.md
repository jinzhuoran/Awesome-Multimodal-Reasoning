# Awesome-Multimodal-Reasoning

A comprehensive and up-to-date collection of state-of-the-art methods and benchmarks in **multimodal reasoning**. 🚀 Contributions and suggestions are highly encouraged!

## 📚 Table of Contents

- [Method](#-method)
  - [Prompt-Augmented Inference](#-prompt-augmented-inference)
  - [Reward-Guided Inference](#-reward-guided-inference)
  - [Supervised Fine-Tuning](#-supervised-fine-tuning)
  - [Reinforcement Fine-Tuning](#-reinforcement-fine-tuning)
  - [Think with Interleaved-Modal](#-think-with-interleaved-modal)
- [Benchmark](#-benchmark)
  - [General Reasoning](#-general-reasoning)
  - [Mathematical Reasoning](#-mathematical-reasoning)
  - [Scientific Reasoning](#-scientific-reasoning)
  - [Logical Reasoning](#-logical-reasoning)
  - [Spatial Reasoning](#-spatial-reasoning)
  - [Temporal Reasoning](#-temporal-reasoning)
  - [Chart Reasoning](#-chart-reasoning)
  - [Multi-Image Reasoning](#-multi-image-reasoning)
  - [Video Reasoning](#-video-reasoning)
  - [Audio Reasoning](#-audio-reasoning)
  - [Text-to-Image Reasoning](#-text-to-image-reasoning)
  - [Modal-Interleaved Reasoning](#-modal-interleaved-reasoning)
- [Survey](#-survey)
    
## 🔧 Method

### 💡 Prompt-Augmented Inference

+ **Inference Retrieval-Augmented Multi-Modal Chain-of-Thoughts Reasoning for Language Models**  [[Paper]](https://ieeexplore.ieee.org/document/10888701) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-ICL_Augmentation-blue)

+ **GNS: Solving Plane Geometry Problems by Neural-Symbolic Reasoning with Multi-Modal LLMs**  [[Paper]](https://ojs.aaai.org/index.php/AAAI/article/view/34679) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **CUE-M: Contextual Understanding and Enhanced Search with Multimodal Large Language Model**  [[Paper]](https://arxiv.org/abs/2411.12287) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Knowledge-brightgreen)![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Retrieval_Augmentation-blue)

+ **PKRD-CoT: A Unified Chain-of-Thought Prompting for Multi-Modal Large Language Models in Autonomous Driving**  [[Paper]](https://arxiv.org/abs/2412.02025) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-Autonomous_Driving-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **Thinking Before Looking: Improving Multimodal LLM Reasoning via Mitigating Visual Hallucination**  [[Paper]](https://arxiv.org/abs/2411.12591) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **GeoCoder: Solving Geometry Problems by Generating Modular Code through Vision-Language Models**  [[Paper]](https://arxiv.org/abs/2410.13510) ![](https://img.shields.io/badge/Oct-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **Beyond Lines and Circles: Unveiling the Geometric Reasoning Gap in Large Language Models**  [[Paper]](https://arxiv.org/abs/2402.03877) ![](https://img.shields.io/badge/Sep-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **Mutli-Step Chain-of-Thought in Geometry Problem Solving**  [[Paper]](https://ieeexplore.ieee.org/document/10800087) ![](https://img.shields.io/badge/Sep-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **A Picture Is Worth a Graph: A Blueprint Debate Paradigm for Multimodal Reasoning**  [[Paper]](https://arxiv.org/abs/2403.14972) ![](https://img.shields.io/badge/Aug-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **Retrieval Meets Reasoning: Even High-school Textbook Knowledge Benefits Multimodal Reasoning**  [[Paper]](https://arxiv.org/abs/2405.20834) ![](https://img.shields.io/badge/May-2024-red) ![](https://img.shields.io/badge/Task-Science-brightgreen)![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Retrieval_Augmentation-blue)

+ **Cantor: Inspiring Multimodal Chain-of-Thought of MLLM**  [[Paper]](https://arxiv.org/abs/2404.16033) ![](https://img.shields.io/badge/Apr-2024-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **Compositional Chain-of-Thought Prompting for Large Multimodal Models**  [[Paper]](https://arxiv.org/abs/2311.17076) ![](https://img.shields.io/badge/Apr-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Perception_Augmentation-blue)

+ **TextCoT: Zoom In for Enhanced Multimodal Text-Rich Image Understanding**  [[Paper]](https://arxiv.org/abs/2404.09797) ![](https://img.shields.io/badge/Apr-2024-red) ![](https://img.shields.io/badge/Task-Scene-brightgreen) ![](https://img.shields.io/badge/Task-Chart-brightgreen) ![](https://img.shields.io/badge/Method-Perception_Augmentation-blue)

+ **Retrieval-Augmented Multi-Modal Chain-of-Thoughts Reasoning for Large Language Models**  [[Paper]](https://arxiv.org/abs/2312.01714) ![](https://img.shields.io/badge/Mar-2024-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-ICL_Augmentation-blue)

+ **Scaffolding Coordinates to Promote Vision-Language Coordination in Large Multi-Modal Models**  [[Paper]](https://arxiv.org/abs/2402.12058) ![](https://img.shields.io/badge/Feb-2024-red) ![](https://img.shields.io/badge/Task-Compositional-brightgreen) ![](https://img.shields.io/badge/Task-Spatial-brightgreen) ![](https://img.shields.io/badge/Method-Perception_Augmentation-blue)

+ **CoCoT: Contrastive Chain-of-Thought Prompting for Large Multimodal Models with Multiple Image Inputs**  [[Paper]](https://arxiv.org/abs/2401.02582) ![](https://img.shields.io/badge/Jan-2024-red) ![](https://img.shields.io/badge/Task-Logic-brightgreen) ![](https://img.shields.io/badge/Method-Perception_Augmentation-blue)

+ **DDCoT: Duty-Distinct Chain-of-Thought Prompting for Multimodal Reasoning in Language Models**  [[Paper]](https://arxiv.org/abs/2310.16436) ![](https://img.shields.io/badge/Oct-2023-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)

+ **MM-REACT: Prompting ChatGPT for Multimodal Reasoning and Action**  [[Paper]](https://arxiv.org/abs/2303.11381) ![](https://img.shields.io/badge/Mar-2023-red) ![](https://img.shields.io/badge/Task-Spatial-brightgreen) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)
  
+ **See, Think, Confirm: Interactive Prompting Between Vision and Language Models for Knowledge-based Visual Reasoning**  [[Paper]](https://arxiv.org/abs/2301.05226) ![](https://img.shields.io/badge/Jan-2023-red) ![](https://img.shields.io/badge/Task-Knowledge-brightgreen) ![](https://img.shields.io/badge/Method-Reasoning_Structure_Augmentation-blue)


### 🎯 Reward-Guided Inference

#### Reward Modeling

+ **MM-PRM: Enhancing Multimodal Mathematical Reasoning with Scalable Step-Level Supervision** [[Paper]](https://arxiv.org/abs/2505.13427) ![](https://img.shields.io/badge/June-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen)    ![](https://img.shields.io/badge/Method-Process_Reward-blue)

+ **Athena: Enhancing Multimodal Reasoning with Data-efficient Process Reward Models** [[Paper]](https://arxiv.org/abs/2506.09532) ![](https://img.shields.io/badge/June-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-General-brightgreen)     ![](https://img.shields.io/badge/Method-Process_Reward-blue)

+ **R1-Reward: Training Multimodal Reward Model Through Stable Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.02835) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen)   ![](https://img.shields.io/badge/Task-General-brightgreen)  ![](https://img.shields.io/badge/Method-Outcome_Reward-blue)

+ **URSA: Understanding and Verifying Chain-of-Thought Reasoning in MultimodalMathematics** [[Paper]](https://arxiv.org/abs/2501.04686) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Process_Reward-blue)

+ **InternLM-XComposer2.5-Reward: A Simple Yet Effective Multi-Modal Reward Model** [[Paper]](https://arxiv.org/abs/2501.12368) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Outcome_Reward-blue)


+ **VisualPRM: An Effective Process Reward Model for Multimodal Reasoning** [[Paper]](https://arxiv.org/abs/2503.10291) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen)  ![](https://img.shields.io/badge/Method-Process_Reward-blue)

- **Unified Multimodal Chain-of-Thought Reward Model through Reinforcement Fine-Tuning** [[Paper]](https://arxiv.org/abs/2505.03318) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen)  ![](https://img.shields.io/badge/Method-Outcome_Reward-blue)

- **Skywork-VL Reward: An Effective Reward Model for Multimodal Understanding and Reasoning** [[Paper]](https://arxiv.org/abs/2505.07263) ![](https://img.shields.io/badge/May-2025-red)  ![](https://img.shields.io/badge/Task-General-brightgreen)  ![](https://img.shields.io/badge/Method-Outcome_Reward-blue)

- **Generative RLHF‑V: Learning Principles from Multi‑modal Human Preference** [[Paper]](https://arxiv.org/abs/2505.18531) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Outcome_Reward-blue) ![](https://img.shields.io/badge/Method-RL-blue) 

- **MR. Judge: Multimodal Reasoner as a Judge hkust** [[Paper]](https://arxiv.org/abs/2505.13403) ![](https://img.shields.io/badge/May-2025-red)![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Outcome_Reward-blue) ![](https://img.shields.io/badge/Method-SFT-blue)


+ **Benchmarking Multimodal CoT Reward Model Stepwise by Visual Program** [[Paper]](https://arxiv.org/abs/2504.06606) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen)   ![](https://img.shields.io/badge/Task-General-brightgreen)  ![](https://img.shields.io/badge/Method-Process_Reward-blue)


+ **PRM-BAS: Enhancing Multimodal Reasoning through PRM-guided Beam Annealing Search** [[Paper]](https://arxiv.org/abs/2504.10222) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-Logic-brightgreen)  ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Task-Chart-brightgreen)    ![](https://img.shields.io/badge/Method-Process_Reward-blue)

- **The devil is in the details: Tackling unimodal spurious correlations for generalizable multimodal reward models** [[Paper]](https://arxiv.org/abs/2503.03122) ![](https://img.shields.io/badge/Mar-2025-red)  ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Outcome_Reward-blue) ![](https://img.shields.io/badge/Method-SFT-blue)

+ **MM-Verify: Enhancing Multimodal Reasoning with Chain-of-Thought
Verification** [[Paper]](https://arxiv.org/abs/2502.13383) ![](https://img.shields.io/badge/Feb-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Outcome_Reward-blue)

+ **Progressive Multimodal Reasoning via Active Retrieval** [[Paper]](https://arxiv.org/abs/2412.14835) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen)  ![](https://img.shields.io/badge/Method-Process_Reward-blue)

+ **VLRMBench: A Comprehensive and Challenging Benchmark for Vision-Language Reward Models** [[Paper]](https://arxiv.org/abs/2503.07478) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Benchmark-blue)

+ **Multimodal RewardBench: Holistic Evaluation of Reward Models for Vision Language Models** [[Paper]](https://arxiv.org/abs/2502.14191) ![](https://img.shields.io/badge/Feb-2025-red) ![](https://img.shields.io/badge/Benchmark-blue)

+ **MM-RLHF: The Next Step Forward in Multimodal LLM Alignment** [[Paper]](https://arxiv.org/abs/2502.10391) ![](https://img.shields.io/badge/Feb-2025-red)  ![](https://img.shields.io/badge/Benchmark-blue)



#### Search Strategy

+ **VReST: Enhancing Reasoning in Large Vision-Language Models through Tree Search and Self-Reward Mechanism** [[Paper]](https://arxiv.org/abs/2506.08691) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-Chart-brightgreen) ![](https://img.shields.io/badge/Method-MCTS-blue) ![](https://img.shields.io/badge/Method-Self_Reward-blue)

+ **Socratic-MCTS: Test-Time Visual Reasoning by Asking the Right Questions** [[Paper]](https://arxiv.org/abs/2506.08927) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-MCTS-blue) ![](https://img.shields.io/badge/Method-Self_Reward-blue)

+ **CyberV: Cybernetics for Test-time Scaling in Video Understanding** [[Paper]](https://arxiv.org/abs/2506.07971) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-BoN-blue) ![](https://img.shields.io/badge/Method-Self_Reward-blue)

+ **Boosting Multimodal Reasoning with Automated Structured Thinking** [[Paper]](https://arxiv.org/abs/2502.02339) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen)![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Task-Chart-brightgreen) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-MCTS-blue) ![](https://img.shields.io/badge/Method-Self_Reward-blue) ![](https://img.shields.io/badge/Method-Outcome_Reward-blue)

+ **PRM-BAS: Enhancing Multimodal Reasoning through PRM-guided Beam Annealing Search** [[Paper]](https://arxiv.org/abs/2504.10222) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-Chart-brightgreen) ![](https://img.shields.io/badge/Task-Logic-brightgreen) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-Beam_Search-blue) ![](https://img.shields.io/badge/Method-Process_Reward-blue)

+ **VisuoThink: Empowering LVLM Reasoning with Multimodal Tree Search** [[Paper]](https://arxiv.org/abs/2504.09130) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-Spatial-brightgreen)  ![](https://img.shields.io/badge/Method-MCTS-blue) ![](https://img.shields.io/badge/Method-Self_Reward-blue)

+ **From Trial to Triumph: Advancing Long Video Understanding via Visual
Context Sample Scaling and Self-reward Alignment** [[Paper]](https://arxiv.org/abs/2503.20472) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-BoN-blue) ![](https://img.shields.io/badge/Method-Self_Reward-blue)

+ **VideoTree: Adaptive Tree-based Video Representation for LLM Reasoning on Long Videos** [[Paper]](https://arxiv.org/abs/2405.19209) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen)  ![](https://img.shields.io/badge/Method-Tree_Search-blue) ![](https://img.shields.io/badge/Method-Self_Reward-blue)

+ **LLaVA-CoT: Let Vision Language Models Reason Step-by-Step** [[Paper]](https://arxiv.org/abs/2411.10440) ![](https://img.shields.io/badge/Feb-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Beam_Search-blue) ![](https://img.shields.io/badge/Method-Self_Reward-blue)
  
+ **Progressive Multimodal Reasoning via Active Retrieval** [[Paper]](https://arxiv.org/pdf/2412.14835) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-MCTS-blue) ![](https://img.shields.io/badge/Method-Process_Reward-blue)

+ **Mulberry: Empowering MLLM with o1-like Reasoning and Reflection via Collective Monte Carlo Tree Search** [[Paper]](https://arxiv.org/abs/2412.18319) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Task-Chart-brightgreen) ![](https://img.shields.io/badge/Method-MCTS-blue) ![](https://img.shields.io/badge/Method-Process_Reward-blue)

### 🎓 Supervised Fine-Tuning

- **ReasonGen‑R1: CoT for Autoregressive Image Generation models through SFT and RL** [[Paper]](https://arxiv.org/abs/2505.24875#:~:text=We%20introduce%20ReasonGen-R1%2C%20a%20two-stage%20framework%20that%20first,refines%20its%20outputs%20using%20Group%20Relative%20Policy%20Optimization.) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Text_to_Image-brightgreen) ![](https://img.shields.io/badge/Method-Data_synthesis-blue)

- **UniVG-R1: Reasoning Guided Universal Visual Grounding with Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.14231) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Spatial-brightgreen) ![](https://img.shields.io/badge/Method-RFT-blue)


- **VideoPath-LLaVA: Pathology Diagnostic Reasoning Through Video Instruction Tuning** [[Paper]](https://arxiv.org/abs/2505.04192) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **Chain-of-Frames: Advancing Video Understanding in Multimodal LLMs via Frame-Aware Reasoning** [[Paper]](https://arxiv.org/abs/2506.00318) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **Understand, Think, and Answer: Advancing Visual Reasoning with Large Multimodal Models** [[Paper]](https://arxiv.org/abs/2505.20753) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Science_Chart-brightgreen) ![](https://img.shields.io/badge/Method-CoT-blue)

- **Sherlock: Self-Correcting Reasoning in Vision-Language Models** [[Paper]](https://arxiv.org/abs/2505.22651) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Self_Correction-blue)

- **Weaving Context Across Images: Improving Vision-Language Models through Focus-Centric Visual Chains** [[Paper]](https://arxiv.org/abs/2504.20199#:~:text=In%20this%20work%2C%20we%20propose%20Focus-Centric%20Visual%20Chain%2C,VLMs%27perception%2C%20comprehension%2C%20and%20reasoning%20abilities%20in%20multi-image%20scenarios.) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)


- **Describe-then-Reason: Improving Multimodal Mathematical Reasoning through Visual Comprehension Training** [[Paper]](https://arxiv.org/abs/2404.14604) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue) ![](https://img.shields.io/badge/Method-Pre_train-blue)


- **SoTA with Less: MCTS-Guided Sample Selection for Data-Efficient Visual Reasoning Self-Improvement** [[Paper]](https://arxiv.org/abs/2504.07934) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)


- **SFT or RL? An Early Investigation into Training R1-Like Reasoning Large Vision-Language Models** [[Paper]](https://arxiv.org/abs/2504.11468#:~:text=This%20work%20revisits%20the%20dominant%20supervised%20fine-tuning%20%28SFT%29,inducing%20%60%60pseudo%20reasoning%20paths%27%27%20imitated%20from%20expert%20models.) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math_Science_General-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **Kimi-VL Technical Report** [[Paper]](https://arxiv.org/abs/2504.07491) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math_Science_General_Video-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)


- **Unsupervised Visual Chain-of-Thought Reasoning via Preference Optimization** [[Paper]](https://arxiv.org/abs/2504.18397#:~:text=In%20this%20paper%2C%20we%20introduce%20Unsupervised%20Visual%20CoT,framework%20for%20image-level%20CoT%20reasoning%20via%20preference%20optimization.) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-Unsupervised_CoT-blue)

- **Virgo: A Preliminary Exploration on Reproducing o1-like MLLM** [[Paper]](https://arxiv.org/abs/2501.01904#:~:text=To%20address%20this%20issue%2C%20in%20this%20paper%2C%20we,slow-thinking%20system%2C%20Virgo%20%28Visual%20reasoning%20with%20long%20thought%29.) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math&Science-brightgreen) ![](https://img.shields.io/badge/Method-Self_Distillation-blue) ![](https://img.shields.io/badge/Method-FT-blue)


- **Perception in Reflection** [[Paper]](https://arxiv.org/abs/2504.07165) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-Self_Critique-blue) ![](https://img.shields.io/badge/Method-SFT-blue)


- **UI-R1: Enhancing Efficient Action Prediction of GUI Agents by Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2503.21620) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-UI-brightgreen) ![](https://img.shields.io/badge/Method-RFT-blue)

- **Embodied-Reasoner: Synergizing Visual Search, Reasoning, and Action for Embodied Interactive Tasks** [[Paper]](https://arxiv.org/abs/2503.21696) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Spatial_Embodied-brightgreen) ![](https://img.shields.io/badge/Method-MCTS-blue)

- **Audio-Reasoner: Improving Reasoning Capability in Large Audio Language Models** [[Paper]](https://arxiv.org/abs/2503.02318) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Audio-brightgreen) ![](https://img.shields.io/badge/Method-CoT-blue) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **AURELIA: Test-time Reasoning Distillation in Audio-Visual LLMs** [[Paper]](https://arxiv.org/abs/2503.23219) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Audio-brightgreen) ![](https://img.shields.io/badge/Method-Distillation-blue)

- **Reason-RFT: Reinforcement Fine-Tuning for Visual Reasoning** [[Paper]](https://arxiv.org/abs/2503.20752) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RFT-blue)

- **ST-Think: How Multimodal Large Language Models Reason About 4D Worlds from Ego-Centric Videos** [[Paper]](https://arxiv.org/abs/2503.12542) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Video_Spatial-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **Superficial Self-Improved Reasoners Benefit from Model Merging** [[Paper]](https://arxiv.org/abs/2503.02103) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Model_Merging-blue)

- **Vision-R1: Incentivizing Reasoning Capability in Multimodal Large Language Models** [[Paper]](https://arxiv.org/abs/2503.06749) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Math_Science-brightgreen) ![](https://img.shields.io/badge/Method-RFT-blue)

- **video-SALMONN-o1: Reasoning-enhanced Audio-visual Large Language Model** [[Paper]](https://arxiv.org/abs/2502.11775) ![](https://img.shields.io/badge/Feb-2025-red) ![](https://img.shields.io/badge/Task-Video_Audio-brightgreen) ![](https://img.shields.io/badge/Method-pDPO-blue) ![](https://img.shields.io/badge/Method-Audio_Visual-blue)


- **MMC: Iterative Refinement of VLM Reasoning via MCTS-based Multimodal Critique** [[Paper]](https://arxiv.org/abs/2504.11009) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Chart-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-MCTS-blue)

- **URSA: Understanding and Verifying Chain-of-thought Reasoning in Multimodal Mathematics** [[Paper]](https://arxiv.org/abs/2501.04686) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Self_Distill-blue)

- **GThinker: Towards General Multimodal Reasoning via Cue-Guided Rethinking** [[Paper]](https://arxiv.org/abs/2506.01078) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Science_General_Math-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)


- **Audio-CoT: Exploring Chain-of-Thought Reasoning in Large Audio Language Model** [[Paper]](https://arxiv.org/abs/2501.07246) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Audio-brightgreen) ![](https://img.shields.io/badge/Method-CoT-blue)


- **LlamaV-o1: Rethinking Step-by-step Visual Reasoning in LLMs** [[Paper]](https://arxiv.org/abs/2501.06186) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Science_Chart-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **RedStar: Does Scaling Long-CoT Data Unlock Better Slow-Reasoning Systems?** [[Paper]](https://arxiv.org/abs/2501.11284#:~:text=In%20this%20work%2C%20we%20explore%20the%20untapped%20potential,pioneering%20the%20development%20of%20a%20slow-thinking%20model%2C%20RedStar.) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-LongCoT-blue)

- **Mulberry: Empowering MLLM with o1-like Reasoning and Reflection via Collective Monte Carlo Tree Search** [[Paper]](https://arxiv.org/abs/2412.18319) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Collective_MCTS-blue)

- **Geo-LLaVA: A Large Multi-Modal Model for Solving Geometry Math Problems with Meta In-Context Learning** [[Paper]](https://arxiv.org/abs/2412.10455#:~:text=Additionally%2C%20we%20propose%20a%20Large%20Multi-modal%20Model%20%28LMM%29,in-context%20learning%20%28ICL%29%20during%20inference%20to%20improve%20performance.) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-In_Context_Learning-blue)

- **Enhancing the Reasoning Ability of Multimodal Large Language Models via Mixed Preference Optimization** [[Paper]](https://arxiv.org/abs/2411.10442#:~:text=Specifically%2C%20%281%29%20on%20the%20data%20side%2C%20we%20design,Preference%20Optimization%20%28MPO%29%2C%20which%20boosts%20multimodal%20CoT%20performance.) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-Science_General-brightgreen) ![](https://img.shields.io/badge/Method-Preference_Optimization-blue)

- **Insight-V: Exploring Long-Chain Visual Reasoning with Multimodal Large Language Models** [[Paper]](https://arxiv.org/abs/2411.14432) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-Science_General_Math_Chart-brightgreen) ![](https://img.shields.io/badge/Method-Modular_Reasoning-blue)


- **LLaVA-CoT: Let Vision Language Models Reason Step-by-Step** [[Paper]](https://arxiv.org/abs/2411.10440) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **AtomThink: A Slow Thinking Framework for Multimodal Mathematical Reasoning** [[Paper]](https://arxiv.org/abs/2411.11930) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-PRM-blue)

- **TripletCLIP: Improving Compositional Reasoning of CLIP via Synthetic Vision-Language Negatives** [[Paper]](https://arxiv.org/abs/2411.02545) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-Contrastive_Learning-blue)

- **Vision-Language Models Can Self-Improve Reasoning via Reflection** [[Paper]](https://arxiv.org/abs/2411.00855) ![](https://img.shields.io/badge/Oct-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Self_Reflection-blue)

- **Sparkle: Mastering Basic Spatial Capabilities in Vision Language Models Elicits Generalization to Spatial Reasoning** [[Paper]](https://arxiv.org/abs/2410.16162) ![](https://img.shields.io/badge/Oct-2024-red) ![](https://img.shields.io/badge/Task-Spatial-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)


- **Improve Vision Language Model Chain-of-thought Reasoning** [[Paper]](https://arxiv.org/abs/2410.16198) ![](https://img.shields.io/badge/Oct-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-DPO-blue)

- **LLaVA-MoD: Making LLaVA Tiny via MoE Knowledge Distillation** [[Paper]](https://arxiv.org/abs/2408.15881#:~:text=We%20introduce%20LLaVA-MoD%2C%20a%20novel%20framework%20designed%20to,%28s-MLLM%29%20by%20distilling%20knowledge%20from%20large-scale%20MLLM%20%28l-MLLM%29.) ![](https://img.shields.io/badge/Aug-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Distillation-blue) ![](https://img.shields.io/badge/Method-MOE-blue)


- **MAVIS: Mathematical Visual Instruction Tuning** [[Paper]](https://arxiv.org/abs/2407.08739) ![](https://img.shields.io/badge/Jul-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Contrastive_Learning-blue)

- **Math-LLaVA: Bootstrapping Mathematical Reasoning for Multimodal Large Language Models** [[Paper]](https://arxiv.org/abs/2406.17294) ![](https://img.shields.io/badge/Jun-2024-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Bootstrapping-blue) ![](https://img.shields.io/badge/Method-DPO-blue)


- **From the Least to the Most: Building a Plug-and-Play Visual Reasoner via Data Synthesis** [[Paper]](https://arxiv.org/abs/2406.19934) ![](https://img.shields.io/badge/Jun-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)



- **Video-of thought: Step-by-step video reasoning from perception to cognition** [[Paper]](https://arxiv.org/abs/2501.03230) ![](https://img.shields.io/badge/May-2024-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-Video_of_Thought-blue)

- **Mantis: Interleaved Multi-Image Instruction Tuning** [[Paper]](https://arxiv.org/abs/2405.01483) ![](https://img.shields.io/badge/May-2024-red) ![](https://img.shields.io/badge/Task-Multi_Image-brightgreen) ![](https://img.shields.io/badge/Method-Instruction_Tuning-blue)

- **Visual CoT: Advancing Multi-Modal Language Models with a Comprehensive Dataset and Benchmark for Chain-of-Thought Reasoning** [[Paper]](https://arxiv.org/abs/2403.16999) ![](https://img.shields.io/badge/Mar-2024-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue) ![](https://img.shields.io/badge/Method-Dataset_Contribution-blue)

- **V-STaR: Training Verifiers for Self-Taught Reasoners** [[Paper]](https://arxiv.org/abs/2402.06457) ![](https://img.shields.io/badge/Feb-2024-red) ![](https://img.shields.io/badge/Task-Math_Code-brightgreen) ![](https://img.shields.io/badge/Method-DPO-blue) ![](https://img.shields.io/badge/Method-Test_Time_Verify-blue)


- **G-LLaVA: Solving Geometric Problem with Multi-Modal Large Language Model** [[Paper]](https://arxiv.org/abs/2312.11370) ![](https://img.shields.io/badge/Dec-2023-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Self_Distill-blue)


- **Measuring and Improving Chain-of-Thought Reasoning in Vision-Language Models** [[Paper]](https://arxiv.org/abs/2309.04461) ![](https://img.shields.io/badge/Sep-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Chain_of_Thought-blue)


- **Multimodal Chain-of-Thought Reasoning in Language Models** [[Paper]](https://arxiv.org/abs/2302.00923) ![](https://img.shields.io/badge/Feb-2023-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-Video_of_Thought-blue)


- **STaR: Bootstrapping Reasoning With Reasoning** [[Paper]](https://arxiv.org/abs/2203.14465) ![](https://img.shields.io/badge/Mar-2022-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Self_Improvement-blue) ![](https://img.shields.io/badge/Method-Bootstrapping-blue)



### 🤖 Reinforcement Fine-Tuning

- **PeRL: Permutation-Enhanced Reinforcement Learning for Interleaved Vision-Language Reasoning**  [[Paper]](https://arxiv.org/abs/2506.14907) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Multi_Image-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **AutoVLA: A Vision-Language-Action Model for End-to-End Autonomous Driving with Adaptive Reasoning and Reinforcement Fine-Tuning**  [[Paper]](https://arxiv.org/abs/2506.13757) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Autonomous_Driving-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **Metis-RISE: RL Incentivizes and SFT Enhances Multimodal Reasoning Model Learning**  [[Paper]](https://arxiv.org/abs/2506.13056) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue) ![](https://img.shields.io/badge/Method-RL_&_SFT-blue)

- **Vision Matters: Simple Visual Perturbations Can Boost Multimodal Math Reasoning**  [[Paper]](https://arxiv.org/abs/2506.09736) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **Play to Generalize: Learning to Reason Through Game Play**  [[Paper]](https://arxiv.org/abs/2506.08011) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Game-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **WeThink: Toward General-purpose Vision-Language Reasoning via Reinforcement Learning**  [[Paper]](https://www.arxiv.org/abs/2506.07905) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **DeepVideo-R1: Video Reinforcement Fine-Tuning via Difficulty-aware Regressive GRPO**  [[Paper]](https://arxiv.org/abs/2506.07464) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **Advancing Multimodal Reasoning Capabilities of Multimodal Large Language Models via Visual Perception Reward**  [[Paper]](https://arxiv.org/abs/2506.07218) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Vision-EKIPL: External Knowledge-Infused Policy Learning for Visual Reasoning**  [[Paper]](https://arxiv.org/abs/2506.06856) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **Advancing Multimodal Reasoning: From Optimized Cold Start to Staged Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2506.04207) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **MiMo-VL Technical Report**  [[Paper]](https://arxiv.org/abs/2506.03569) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **SynthRL: Scaling Visual Reasoning with Verifiable Data Synthesis**  [[Paper]](https://arxiv.org/abs/2506.02096) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **SRPO: Enhancing Multimodal LLM Reasoning via Reflection-Aware Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2506.01713) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **GThinker: Towards General Multimodal Reasoning via Cue-Guided Rethinking**  [[Paper]](https://arxiv.org/abs/2506.01078) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **MoDoMoDo: Multi-Domain Data Mixtures for Multimodal LLM Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.24871) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **Reinforcing Video Reasoning with Focused Thinking**  [[Paper]](https://arxiv.org/abs/2505.24718) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **VisualSphinx: Large-Scale Synthetic Vision Logic Puzzles for RL**  [[Paper]](https://arxiv.org/abs/2505.23977) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Puzzle-  ) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **Infi-MMR: Curriculum-based Unlocking Multimodal Reasoning via Phased Reinforcement Learning in Multimodal Small Language Models**  [[Paper]](https://arxiv.org/abs/2505.23091) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **Mixed-R1: Unified Reward Perspective For Reasoning Capability in Multimodal Large Language Models**  [[Paper]](https://arxiv.org/abs/2505.24164) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Unsupervised Post-Training for Multi-Modal LLM Reasoning via GRPO**  [[Paper]](https://arxiv.org/abs/2505.22453) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **TACO: Think-Answer Consistency for Optimized Long-Chain Reasoning and Efficient Data Learning via Reinforcement Learning in LVLMs**  [[Paper]](https://arxiv.org/abs/2505.20777) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Perception-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **Omni-R1: Reinforcement Learning for Omnimodal Reasoning via Two-System Collaboration**  [[Paper]](https://arxiv.org/abs/2505.20256) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Omni-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **One RL to See Them All: Visual Triple Unified Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.18129) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **SophiaVL-R1: Reinforcing MLLMs Reasoning with Thinking Reward**  [[Paper]](https://arxiv.org/abs/2505.17018) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Think or Not? Selective Reasoning via Reinforcement Learning for Vision-Language Models**  [[Paper]](https://arxiv.org/abs/2505.16854) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue) ![](https://img.shields.io/badge/Method-Efficient_Reasoning-blue)

- **R1-ShareVL: Incentivizing Reasoning Capability of Multimodal Large Language Models via Share-GRPO**  [[Paper]](https://arxiv.org/abs/2505.16673) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **WebAgent-R1: Training Web Agents via End-to-End Multi-Turn Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.16421) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Web-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **STAR-R1: Spatial TrAnsformation Reasoning by Reinforcing Multimodal LLMs** [[Paper]](https://arxiv.org/abs/2505.15804) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Spatial-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **UniVG-R1: Reasoning Guided Universal Visual Grounding with Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.14231) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Grounding-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **G1: Bootstrapping Perception and Reasoning Abilities of Vision-Language Model via Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.13426) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Game-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Seed1.5-VL Technical Report**  [[Paper]](https://arxiv.org/abs/2505.07062) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen)

- **Unlocking the Potential of Difficulty Prior in RL-based Multimodal Reasoning**  [[Paper]](https://arxiv.org/abs/2505.13261) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Data_Filtering-blue)

- **VideoRFT: Incentivizing Video Reasoning Capability in MLLMs via Reinforced Fine-Tuning**  [[Paper]](https://arxiv.org/abs/2505.12434) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **EchoInk-R1: Exploring Audio-Visual Reasoning in Multimodal LLMs via Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.04623) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Omni-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **X-Reasoner: Towards Generalizable Reasoning Across Modalities and Domains**  [[Paper]](https://arxiv.org/abs/2505.03981) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **Fast-Slow Thinking for Large Vision-Language Model Reasoning**  [[Paper]](https://arxiv.org/abs/2504.18458) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Skywork R1V2: Multimodal Hybrid Reinforcement Learning for Reasoning**  [[Paper]](https://arxiv.org/abs/2504.16656) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **SARI: Structured Audio Reasoning via Curriculum-Guided Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2504.15900) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Audio-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **NoisyRollout: Reinforcing Visual Reasoning with Data Augmentation**  [[Paper]](https://arxiv.org/abs/2504.13055) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **TinyLLaVA-Video-R1: Towards Smaller LMMs for Video Reasoning**  [[Paper]](https://arxiv.org/abs/2504.09641) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **VL-Rethinker: Incentivizing Self-Reflection of Vision-Language Models with Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2504.08837) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **SoTA with Less: MCTS-Guided Sample Selection for Data-Efficient Visual Reasoning Self-Improvement**  [[Paper]](https://arxiv.org/abs/2504.07934) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Data_Filtering-blue)

- **VLM-R1: A Stable and Generalizable R1-style Large Vision-Language Model**  [[Paper]](https://arxiv.org/abs/2504.07615) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Grounding-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Kimi-VL Technical Report**  [[Paper]](https://arxiv.org/abs/2504.07491) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **VideoChat-R1: Enhancing Spatio-Temporal Perception via Reinforcement Fine-Tuning**  [[Paper]](https://arxiv.org/abs/2504.06958) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Skywork R1V: Pioneering Multimodal Reasoning with Chain-of-Thought**  [[Paper]](https://arxiv.org/abs/2504.05599) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **Rethinking RL Scaling for Vision Language Models: A Transparent, From-Scratch Framework and Comprehensive Evaluation Scheme**  [[Paper]](https://arxiv.org/abs/2504.02587) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **SpaceR: Reinforcing MLLMs in Video Spatial Reasoning**  [[Paper]](https://arxiv.org/abs/2504.01805) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **Improved Visual-Spatial Reasoning via R1-Zero-Like Training**  [[Paper]](https://arxiv.org/abs/2504.00883) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Spatial-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **Exploring the Effect of Reinforcement Learning on Video Understanding: Insights from SEED-Bench-R1**  [[Paper]](https://arxiv.org/abs/2503.24376) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **Boosting MLLM Reasoning with Text-Debiased Hint-GRPO**  [[Paper]](https://arxiv.org/abs/2503.23905) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue)

- **Video-R1: Reinforcing Video Reasoning in MLLMs**  [[Paper]](https://arxiv.org/abs/2503.21776) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **UI-R1: Enhancing Efficient Action Prediction of GUI Agents by Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2503.21620) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Reason-RFT: Reinforcement Fine-Tuning for Visual Reasoning**  [[Paper]](https://arxiv.org/abs/2503.20752) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Perception-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **OpenVLThinker: An Early Exploration to Complex Vision-Language Reasoning via Iterative Self-Improvement**  [[Paper]](https://arxiv.org/abs/2503.17352) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **R1-VL: Learning to Reason with Multimodal Large Language Models via Step-wise Group Relative Policy Optimization**  [[Paper]](https://arxiv.org/abs/2503.12937) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL_Algorithm-blue) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **Reinforcement Learning Outperforms Supervised Fine-Tuning: A Case Study on Audio Question Answering**  [[Paper]](https://arxiv.org/abs/2503.11197) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Audio-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **R1-Onevision: Advancing Generalized Multimodal Reasoning through Cross-Modal Formalization**  [[Paper]](https://arxiv.org/abs/2503.10615) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **LMM-R1: Empowering 3B LMMs with Strong Reasoning Abilities Through Two-Stage Rule-Based RL**  [[Paper]](https://arxiv.org/abs/2503.07536) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **MM-Eureka: Exploring the Frontiers of Multimodal Reasoning with Rule-based Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2503.07365) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **Boosting the Generalization and Reasoning of Vision Language Models with Curriculum Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2503.07065) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **R1-Omni: Explainable Omni-Multimodal Emotion Recognition with Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2503.05379) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Omni-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **R1-Zero's "Aha Moment" in Visual Reasoning on a 2B Non-SFT Model**  [[Paper]](https://arxiv.org/abs/2503.05132) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Spatial-brightgreen) ![](https://img.shields.io/badge/Method-Training_Strategy-blue)

- **Visual-RFT: Visual Reinforcement Fine-Tuning**  [[Paper]](https://arxiv.org/abs/2503.01785) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Perception-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **URSA: Understanding and Verifying Chain-of-thought Reasoning in Multimodal Mathematics**  [[Paper]](https://arxiv.org/abs/2501.04686) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **SAM-R1: Leveraging SAM for Reward Feedback in Multimodal Segmentation via Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.22596) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Segmentation-brightgreen) ![](https://img.shields.io/badge/Method-SAM-blue) ![](https://img.shields.io/badge/Method-RL-blue)

- **VisionReasoner: Unified Visual Perception and Reasoning via Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.12081) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Visual_Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue)

- **ProgRM: Build Better GUI Agents with Progress Rewards** [[Paper]](https://arxiv.org/abs/2505.18121) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-GUI_Agent-brightgreen) ![](https://img.shields.io/badge/Method-Reward_Design-blue)

- **PixelThink: Towards Efficient Chain-of-Pixel Reasoning** [[Paper]](https://arxiv.org/abs/2505.23727) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Visual_Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-Pixelwise_CoT-blue)

- **Visual Abstract Thinking Empowers Multimodal Reasoning**  [[Paper]](https://arxiv.org/abs/2505.20164) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Visual_Abstract-blue)

- **VisualQuality-R1: Reasoning-Induced Image Quality Assessment via Reinforcement Learning to Rank** [[Paper]](https://arxiv.org/abs/2505.14460) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Image_Quality-brightgreen) ![](https://img.shields.io/badge/Method-RL2R-blue)



### 🔀 Think with Interleaved-Modal

#### Think with Images

- **Ψ-0.6: Adaptive Streams of Thought in a Unified Vision-Language World Model**  [[Paper]](https://arxiv.org/abs/2610.32177) ![](https://img.shields.io/badge/Oct-2026-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-SFT_&_RL-blue)

- **Ego-R1: Chain-of-Tool-Thought for Ultra-Long Egocentric Video Reasoning**  [[Paper]](https://arxiv.org/abs/2506.13654) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-SFT_&_RL-blue) ![](https://img.shields.io/badge/Method-Visual_Tool-blue) 

- **VideoDeepResearch: Long Video Understanding With Agentic Tool Using**  [[Paper]](https://arxiv.org/pdf/2506.10821) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) ![](https://img.shields.io/badge/Method-Visual_Tool-blue)

- **Ground-R1: Incentivizing Grounded Visual Reasoning via Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.20272) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Visual_Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue)

- **Visual Agentic Reinforcement Fine-Tuning** [[Paper]](https://arxiv.org/abs/2505.14246) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Agent_Finetune-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue)

- **Delving into RL for Image Generation with CoT: A Study on DPO vs. GRPO** [[Paper]](https://arxiv.org/abs/2505.17017) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Image_Generation-brightgreen) ![](https://img.shields.io/badge/Method-DPO-blue) ![](https://img.shields.io/badge/Method-GRPO-blue)

- **Point-RFT: Improving Multimodal Reasoning with Visually Grounded Reinforcement Finetuning** [[Paper]](https://arxiv.org/abs/2505.19702) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Multimodal_Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-Pointing-blue) ![](https://img.shields.io/badge/Method-RFT-blue)

- **Grounded Reinforcement Learning for Visual Reasoning** [[Paper]](https://arxiv.org/abs/2505.23678) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Visual_Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue)

- **GoT-R1: Unleashing Reasoning Capability of MLLM for Visual Generation with Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.17022) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Visual_Generation-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue)

- **Reinforcing Spatial Reasoning in Vision-Language Models with Interwoven Thinking and Visual Drawing**  [[Paper]](https://arxiv.org/abs/2506.09965) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Spatial-brightgreen) ![](https://img.shields.io/badge/Method-SFT_&_RL-blue) ![](https://img.shields.io/badge/Method-Visual_Drawing-blue) 

- **Multi-Step Visual Reasoning with Visual Tokens Scaling and Verification**  [[Paper]](https://arxiv.org/abs/2506.07235) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen)![](https://img.shields.io/badge/Method-DPO-blue)  ![](https://img.shields.io/badge/Method-Visual_Token-blue)

- **MINT-CoT: Enabling Interleaved Visual Tokens in Mathematical Chain-of-Thought Reasoning**  [[Paper]](https://arxiv.org/abs/2506.05331) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-SFT_&_RL-blue) ![](https://img.shields.io/badge/Method-Visual_Token-blue) 

- **SATORI-R1: Incentivizing Multimodal Reasoning with Spatial Grounding and Verifiable Rewards**  [[Paper]](https://arxiv.org/abs/2505.19094) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-VQA-brightgreen) ![](https://img.shields.io/badge/Method-Visual_Grounding-blue)

- **Visual Thoughts: A Unified Perspective of Understanding Multimodal Chain-of-Thought**  [[Paper]](https://arxiv.org/abs/2505.15510) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Visual_Generation-blue)

- **OpenThinkIMG: Learning to Think with Images via Visual Tool Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.08617) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Chart-brightgreen) ![](https://img.shields.io/badge/Method-SFT_&_RL-blue)  ![](https://img.shields.io/badge/Method-Visual_Tool-blue) 

- **Pixel Reasoner: Incentivizing Pixel-Space Reasoning with Curiosity-Driven Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.15966) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-SFT_&_RL-blue) 

- **GRIT: Teaching MLLMs to Think with Images**  [[Paper]](https://arxiv.org/abs/2505.15879) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue) ![](https://img.shields.io/badge/Method-Visual_Grounding-blue)

- **VTool-R1: VLMs Learn to Think with Images via Reinforcement Learning on Multimodal Tool Use**  [[Paper]](https://arxiv.org/abs/2505.19255) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Structured_Image_Understanding-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue) ![](https://img.shields.io/badge/Method-Visual_Programming-blue)

- **DeepEyes: Incentivizing "Thinking with Images" via Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.14362) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue) ![](https://img.shields.io/badge/Method-Zoom_In-blue)

- **VRAG-RL: Empower Vision-Perception-Based RAG for Visually Rich Information Understanding via Iterative Reasoning with Reinforcement Learning**  [[Paper]](https://arxiv.org/abs/2505.22019) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-RAG-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue) ![](https://img.shields.io/badge/Method-Zoom_In-blue) 

- **Deep Video Discovery: Agentic Search with Tool Use for Long-form Video Understanding**  [[Paper]](https://arxiv.org/abs/2505.18079) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Video-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) 

- **Chain-of-Focus: Adaptive Visual Search and Zooming for Multimodal Reasoning via RL**  [[Paper]](https://arxiv.org/abs/2505.15436) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-SFT_&_RL-blue)  ![](https://img.shields.io/badge/Method-Zooming-blue) 

- **AgentThink: A Unified Framework for Tool-Augmented Chain-of-Thought Reasoning in Vision-Language Models for Autonomous Driving**  [[Paper]](https://arxiv.org/pdf/2505.15298) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Autonomous_Driving-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-SFT_&_RL-blue) 

- **Visual Planning: Let's Think Only with Images**  [[Paper]](http://export.arxiv.org/abs/2505.11409) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue) 

- **MathCoder-VL: Bridging Vision and Code for Enhanced Multimodal Mathematical Reasoning**  [[Paper]](https://www.arxiv.org/abs/2505.10557) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **VisualToolAgent (VisTA): A Reinforcement Learning Framework for Visual Tool Selection**  [[Paper]](https://arxiv.org/abs/2505.20289#:~:text=We%20introduce%20VisTA%2C%20a%20new%20reinforcement%20learning%20framework,from%20a%20diverse%20library%20based%20on%20empirical%20performance.) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue) 

- **Don't Look Only Once: Towards Multimodal Interactive Reasoning with Selective Visual Revisitation**  [[Paper]](https://arxiv.org/abs/2505.18842) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Math-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **VLM-R3: Region Recognition, Reasoning, and Refinement for Enhanced Multimodal Chain-of-Thought**  [[Paper]](https://arxiv.org/abs/2505.16192) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-RL-blue)

- **Grounded Reinforcement Learning for Visual Reasoning**  [[Paper]](https://arxiv.org/abs/2505.23678v1) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method--blue) 

- **Visual Agentic Reinforcement Fine-Tuning**  [[Paper]](https://arxiv.org/abs/2505.14246v1) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue) 

- **Active-O3: Empowering Multimodal Large Language Models with Active Perception via GRPO**  [[Paper]](https://arxiv.org/abs/2505.21457) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-RL-blue)

- **DyFo: A Training-Free Dynamic Focus Visual Search for Enhancing LMMs in Fine-Grained Visual Understanding**  [[Paper]](https://arxiv.org/abs/2504.14920) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-Spaial_Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) 

- **Perception in Reflection**  [[Paper]](https://arxiv.org/abs/2504.07165) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **CoT-VLA: Visual Chain-of-Thought Reasoning for Vision-Language-Action Models** [[Paper]](https://arxiv.org/abs/2503.22020) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-VLA-brightgreen)  ![](https://img.shields.io/badge/Method-Visual-Generation-blue)

- **Grounded Chain-of-Thought for Multimodal Large Language Models**  [[Paper]](https://arxiv.org/abs/2503.12799) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-Visual-Grounding-blue)

- **Seg-Zero: Reasoning-Chain Guided Segmentation via Cognitive Reinforcement** [[Paper]](https://arxiv.org/abs/2503.06520) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Segmentation-brightgreen) ![](https://img.shields.io/badge/Method-CoT-blue) ![](https://img.shields.io/badge/Method-RL-blue)

- **CMMCoT: Enhancing Complex Multi-Image Comprehension via Multi-Modal Chain-of-Thought and Memory Augmentation** [[Paper]](https://arxiv.org/abs/2503.05255) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Multi-Image-brightgreen) (https://img.shields.io/badge/Method-SFT-blue)

- **ReFocus: Visual Editing as a Chain of Thought for Structured Image Understanding**  [[Paper]](https://arxiv.org/abs/2501.05452) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Structured_Image_Understanding-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **Imagine while Reasoning in Space: Multimodal Visualization-of-Thought**  [[Paper]](https://arxiv.org/abs/2501.07542) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Spatial_Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue) ![](https://img.shields.io/badge/Method-Visual_Generation-blue)

- **Can We Generate Images with CoT? Let's Verify and Reinforce Image Generation Step by Step** [[Paper]](https://arxiv.org/abs/2501.13926) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-Image_Generation-brightgreen) ![](https://img.shields.io/badge/Method-CoT-blue) ![](https://img.shields.io/badge/Method-RL-blue)

- **TACO: Learning Multi-modal Action Models with Synthetic Chains-of-Thought-and-Action**  [[Paper]](https://arxiv.org/abs/2412.05479) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **Perception Tokens Enhance Visual Reasoning in Multimodal Language Models**  [[Paper]](https://arxiv.org/abs/2412.03548) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-Counting-brightgreen) ![](https://img.shields.io/badge/Method-Perception_Tokens-blue)

- **PKRD-CoT: A Unified Chain-of-thought Prompting for Multi-Modal Large Language Models in Autonomous Driving**  [[Paper]](https://arxiv.org/abs/2412.02025) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-Autonomous_Driving-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue)

- **Interleaved-Modal Chain-of-Thought**  [[Paper]](https://arxiv.org/abs/2411.19488) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) 

- **ZoomEye: Enhancing Multimodal LLMs with Human-Like Zooming Capabilities through Tree-Based Image Exploration**  [[Paper]](https://arxiv.org/abs/2411.16044) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) 

- **Visual Sketchpad: Sketching as a Visual Chain of Thought for Multimodal Language Models**  [[Paper]](https://arxiv.org/abs/2406.09403) ![](https://img.shields.io/badge/Jun-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) ![](https://img.shields.io/badge/Method-Code_Generation-blue)

- **Chain-of-Spot: Interactive Reasoning Improves Large Vision-Language Models**  [[Paper]](https://arxiv.org/abs/2403.12966) ![](https://img.shields.io/badge/Mar-2024-red) ![](https://img.shields.io/badge/Task-SFT-brightgreen) ![](https://img.shields.io/badge/Method-Visual_QA-blue) 

- **CogCoM: A Visual Language Model with Chain-of-Manipulations Reasoning**  [[Paper]](https://arxiv.org/abs/2402.04236) ![](https://img.shields.io/badge/Feb-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)
  
- **MLLM-Tool: A Multimodal Large Language Model For Tool Agent Learning**  [[Paper]](https://arxiv.org/abs/2401.10727) ![](https://img.shields.io/badge/Jan-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **V\*: Guided Visual Search as a Core Mechanism in Multimodal LLMs**  [[Paper]](https://arxiv.org/abs/2312.14135) ![](https://img.shields.io/badge/Dec-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **Multi-modal Latent Space Learning for Chain-of-Thought Reasoning in Language Models**  [[Paper]](https://arxiv.org/abs/2312.08762) ![](https://img.shields.io/badge/Dec-2023-red) ![](https://img.shields.io/badge/Task-Science-brightgreen) ![](https://img.shields.io/badge/Method-Image_Generation-blue) 

- **Visual Program Distillation: Distilling Tools and Programmatic Reasoning into Vision-Language Models**  [[Paper]](https://openaccess.thecvf.com/content/CVPR2024/papers/Hu_Visual_Program_Distillation_Distilling_Tools_and_Programmatic_Reasoning_into_Vision-Language_CVPR_2024_paper.pdf) ![](https://img.shields.io/badge/Dec-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue) 

- **LLaVA-Plus: Learning to Use Tools for Creating Multimodal Agents**  [[Paper]](https://arxiv.org/abs/2311.05437) ![](https://img.shields.io/badge/Nov-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **Visual CoT: Unleashing Chain-of-Thought Reasoning in Multi-Modal Language Models** [\[Paper\]](https://arxiv.org/abs/2403.16999) ![](https://img.shields.io/badge/Mar-2024-red) ![](https://img.shields.io/badge/Task-Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-Visual_CoT-blue)

- **GPT4Tools: Teaching Large Language Model to Use Tools via Self-instruction**  [[Paper]](https://arxiv.org/abs/2305.18752) ![](https://img.shields.io/badge/May-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **MM-REACT: Prompting ChatGPT for Multimodal Reasoning and Action**  [[Paper]](https://arxiv.org/abs/2303.11381) ![](https://img.shields.io/badge/Mar-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue)

- **HuggingGPT: Solving AI Tasks with ChatGPT and its Friends in Hugging Face**  [[Paper]](https://arxiv.org/abs/2303.17580) ![](https://img.shields.io/badge/Mar-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue)

- **ViperGPT: Visual Inference via Python Execution for Reasoning**  [[Paper]](https://arxiv.org/abs/2303.08128) ![](https://img.shields.io/badge/Mar-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) 

- **Visual ChatGPT: Talking, Drawing and Editing with Visual Foundation Models**  [[Paper]](https://arxiv.org/abs/2303.04671) ![](https://img.shields.io/badge/Mar-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) 

- **Visual Programming: Compositional visual reasoning without training**  [[Paper]](https://arxiv.org/abs/2211.11559) ![](https://img.shields.io/badge/Nov-2022-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Prompt-blue) 



#### Reasoning-Intensive Image Generation

- **ControlThinker: Unveiling Latent Semantics for Controllable Image Generation through Visual Reasoning** [[Paper]](https://arxiv.org/abs/2506.03596) ![](https://img.shields.io/badge/Jun-2025-red)

- **UniRL: Self‑Improving Unified Multimodal Models via Supervised and Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.23380) ![](https://img.shields.io/badge/May-2025-red)

- **Delving into RL for Image Generation with CoT: A Study on DPO vs. GRPO** [[Paper]](https://arxiv.org/abs/2505.17017) ![](https://img.shields.io/badge/May-2025-red)

- **Self‑Reflective Reinforcement Learning for Diffusion‑based Image Reasoning Generation** [[Paper]](https://arxiv.org/abs/2505.22407) ![](https://img.shields.io/badge/May-2025-red)

- **GoT-R1: Unleashing Reasoning Capability of MLLM for Visual Generation with Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.17022) ![](https://img.shields.io/badge/May-2025-red)
- **T2I Diffusion Model Fine-tuning** [[Paper]](https://arxiv.org/abs/2505.19196) ![](https://img.shields.io/badge/May-2025-red)

- **ReasonGen‑R1: CoT for Autoregressive Image Generation models through SFT and RL** [[Paper]](https://arxiv.org/abs/2505.24875) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-Text_to_Image-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **T2I-R1: Reinforcing Image Generation with Collaborative Semantic-level and Token-level CoT** [[Paper]](https://arxiv.org/abs/2505.00703) ![](https://img.shields.io/badge/May-2025-red)

- **UniGen: Enhanced Training & Test-Time Strategies for Unified Multimodal Understanding and Generation** [[Paper]](https://arxiv.org/abs/2505.14682) ![](https://img.shields.io/badge/May-2025-red)

- **Delving into RL for Image Generation with CoT: A Study on DPO vs. GRPO** [[Paper]](https://arxiv.org/abs/2505.17017) ![](https://img.shields.io/badge/May-2025-red)

- **DanceGRPO: Unleashing GRPO on Visual Generation** [[Paper]](https://arxiv.org/abs/2505.07818) ![](https://img.shields.io/badge/May-2025-red)

- **SimpleAR: Pushing the Frontier of Autoregressive Visual Generation through Pretraining, SFT, and RL** [[Paper]](https://arxiv.org/abs/2504.11455) ![](https://img.shields.io/badge/Apr-2025-red)

- **Complex-Edit: CoT‑Like Instruction Generation for Complexity‑Controllable Image Editing Benchmark** [[Paper]](https://arxiv.org/abs/2504.13143) ![](https://img.shields.io/badge/Apr-2025-red)

- **Transfer between Modalities with MetaQueries** [[Paper]](https://arxiv.org/abs/2504.06256) ![](https://img.shields.io/badge/Apr-2025-red)

- **ImageGen-CoT: Enhancing Text-to-Image In-context Learning with Chain-of-Thought Reasoning** [[Paper]](https://arxiv.org/abs/2503.19312) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Text_to_Image-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-SFT-blue)

- **GoT: Unleashing Reasoning Capability of Multimodal Large Language Model for Visual Generation and Editing** [[Paper]](https://arxiv.org/abs/2503.10639) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Text_to_Image-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue) ![](https://img.shields.io/badge/Method-SFT-blue)

- **MINT: Multi‑modal Chain of Thought in Unified Generative Models for Enhanced Image Generation** [[Paper]](https://arxiv.org/abs/2503.01298) ![](https://img.shields.io/badge/Mar-2025-red)

- **I Think, Therefore l Diffuse: Enabling Multimodal In-Context Reasoning in Diffusion Models** [[Paper]](https://arxiv.org/abs/2502.10458) ![](https://img.shields.io/badge/Feb-2025-red) ![](https://img.shields.io/badge/Task-Text_to_Image-brightgreen) ![](https://img.shields.io/badge/Method-SFT-blue)

- **Can We Generate Images with CoT? Let's Verify and Reinforce Image Generation Step by Step** [[Paper]](https://arxiv.org/abs/2501.13926) ![](https://img.shields.io/badge/Jan-2025-red)

- **IMAGINE-E: Image Generation Intelligence Evaluation of State‑of‑the‑art Text‑to‑Image Models** [[Paper]](https://arxiv.org/abs/2501.13920) ![](https://img.shields.io/badge/Jan-2025-red)

- **Reason-before-Retrieve: One-Stage Reflective Chain-of-Thoughts for Training-Free Zero-Shot Composed Image Retrieval** [[Paper]](https://arxiv.org/abs/2412.11077) ![](https://img.shields.io/badge/Dec-2024-red)

- **SketchAgent: Language-Driven Sequential Sketch Generation** [[Paper]](https://arxiv.org/abs/2411.17673) ![](https://img.shields.io/badge/Nov-2024-red)

- **SEED‑X: Multimodal Models with Unified Multi‑granularity Comprehension and Generation** [[Paper]](https://arxiv.org/abs/2404.14396) ![](https://img.shields.io/badge/Apr-2024-red)

- **Generating images with multimodal language models** [\[Paper\]](https://arxiv.org/abs/2305.17216) ![](https://img.shields.io/badge/May-2023-red) ![](https://img.shields.io/badge/Task-Image_Generation-brightgreen) ![](https://img.shields.io/badge/Method-Unified_Model-blue)

- **Minigpt-5: Interleaved vision-and-language generation via generative vokens** [\[Paper\]](https://arxiv.org/abs/2310.02239) ![](https://img.shields.io/badge/Oct-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Generative_Voken-blue)

- **Generative multimodal models are in-context learners** [\[Paper\]](https://arxiv.org/abs/2312.13286) ![](https://img.shields.io/badge/Dec-2023-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-In_Context_Learning-blue)

- **Show-o: One single transformer to unify multimodal understanding and generation** [\[Paper\]](https://arxiv.org/abs/2408.12528) ![](https://img.shields.io/badge/Aug-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Unified_Model-blue)

- **Transfusion: Predict the Next Token and Diffuse Images with One Multi-Modal Model** [\[Paper\]](https://arxiv.org/abs/2408.11039) ![](https://img.shields.io/badge/Aug-2024-red) ![](https://img.shields.io/badge/Task-Image_Generation-brightgreen) ![](https://img.shields.io/badge/Method-Token_&_Diffusion-blue)

- **Emu3: Next-Token Prediction is All You Need** [\[Paper\]](https://arxiv.org/abs/2409.18869) ![](https://img.shields.io/badge/Sep-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Next_Token_Prediction-blue)

- **Janus: Decoupling Visual Encoding for Unified Multimodal Understanding and Generation** [\[Paper\]](https://arxiv.org/abs/2410.13848) ![](https://img.shields.io/badge/Oct-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Decoupled_Encoding-blue)

- **Metamorph: Multimodal understanding and generation via instruction tuning** [\[Paper\]](https://arxiv.org/abs/2412.14164) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Instruction_Tuning-blue)

- **LMFusion: Adapting Pretrained Language Models for Multimodal Generation** [\[Paper\]](https://arxiv.org/abs/2412.15188) ![](https://img.shields.io/badge/Dec-2024-red) ![](https://img.shields.io/badge/Task-Multimodal_Generation-brightgreen) ![](https://img.shields.io/badge/Method-LM_Adaptation-blue)

- **Janus-Pro: Unified Multimodal Understanding and Generation with Data and Model Scaling** [\[Paper\]](https://arxiv.org/abs/2501.17811) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Scaling_Laws-blue)

- **Advancing vision-language models in front-end development via data synthesis** [\[Paper\]](https://arxiv.org/abs/2503.01619) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-Frontend_Code-brightgreen) ![](https://img.shields.io/badge/Method-Data_Synthesis-blue)

- **BLIP3-o: A Family of Fully Open Unified Multimodal Models-Architecture, Training and Dataset** [\[Paper\]](https://arxiv.org/abs/2505.09568) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Unified_Model-blue)

- **Emerging properties in unified multimodal pretraining** [\[Paper\]](https://arxiv.org/abs/2505.14683) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Pretraining-blue)

- **Thinking with Generated Images** [\[Paper\]](https://arxiv.org/abs/2505.22525) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-General-brightgreen) ![](https://img.shields.io/badge/Method-Image_Guided_CoT-blue)


## 🧪 Benchmark

### 🧠 General Reasoning

- **MMMR: Benchmarking Massive Multi-Modal Reasoning Tasks**  [[Paper]](https://arxiv.org/abs/2505.16459) [[Dataset]](https://huggingface.co/datasets/csegirl/MMMR) ![](https://img.shields.io/badge/May-2025-red) 

- **RBench-V: A Primary Assessment for Visual Reasoning Models with Multi-modal Outputs**  [[Paper]](https://arxiv.org/abs/2505.16770) [[Dataset]](https://huggingface.co/datasets/R-Bench/R-Bench-V) ![](https://img.shields.io/badge/May-2025-red) 

- **ChartMuseum: Testing Visual Reasoning Capabilities of Large Vision-Language Models**  [[Paper]](https://arxiv.org/abs/2505.13444) [[Dataset]](https://huggingface.co/datasets/lytang/ChartMuseum) ![](https://img.shields.io/badge/May-2025-red) 

- **MIRAGE: A Multi-modal Benchmark for Spatial Perception, Reasoning, and Intelligence**  [[Paper]](https://arxiv.org/abs/2505.10604) [[Dataset]](https://huggingface.co/datasets/Mmoment/Mirage_Multimodal_Benchmark) ![](https://img.shields.io/badge/May-2025-red) 

- **On Path to Multimodal Generalist: General-Level and General-Bench**  [[Paper]](https://arxiv.org/abs/2505.04620) [[Dataset]](https://huggingface.co/General-Level) ![](https://img.shields.io/badge/May-2025-red) 

- **R-Bench: Graduate-level Multi-disciplinary Benchmarks for LLM & MLLM Complex Reasoning Evaluation**  [[Paper]](https://arxiv.org/abs/2505.02018) [[Dataset]](https://huggingface.co/datasets/R-Bench/R-Bench) ![](https://img.shields.io/badge/May-2025-red) 

- **VisuLogic: A Benchmark for Evaluating Visual Reasoning in Multi-modal Large Language Models**  [[Paper]](https://arxiv.org/abs/2504.15279) [[Dataset]](https://huggingface.co/datasets/VisuLogic/VisuLogic) ![](https://img.shields.io/badge/Apr-2025-red) 

- **MDK12-Bench: A Multi-Discipline Benchmark for Evaluating Reasoning in Multimodal Large Language Models**  [[Paper]](https://arxiv.org/abs/2504.05782) [[Dataset]](https://github.com/LanceZPF/MDK12?tab=readme-ov-file#-datasets) ![](https://img.shields.io/badge/Apr-2025-red)

- **MME-Unify: A Comprehensive Benchmark for Unified Multimodal Understanding and Generation Models**  [[Paper]](https://arxiv.org/abs/2504.03641) [[Dataset]](https://huggingface.co/datasets/wulin222/MME-Unify) ![](https://img.shields.io/badge/Apr-2025-red) 

- **MME-CoT: Benchmarking Chain-of-Thought in Large Multimodal Models for Reasoning Quality, Robustness, and Efficiency**  [[Paper]](https://arxiv.org/abs/2502.09621) [[Dataset]](https://huggingface.co/datasets/CaraJ/MME-CoT) ![](https://img.shields.io/badge/Feb-2025-red) 

- **MM-IQ: Benchmarking Human-Like Abstraction and Reasoning in Multimodal Models**  [[Paper]](https://arxiv.org/abs/2502.00698) [[Dataset]](https://huggingface.co/datasets/huanqia/MM-IQ) ![](https://img.shields.io/badge/Feb-2025-red) 

- **Can MLLMs Reason in Multimodality? EMMA: An Enhanced MultiModal ReAsoning Benchmark**  [[Paper]](https://arxiv.org/abs/2501.05444) [[Dataset]](https://huggingface.co/datasets/luckychao/EMMA) ![](https://img.shields.io/badge/Jan-2025-red) 

- **MEGA-Bench: Scaling Multimodal Evaluation to over 500 Real-World Tasks**  [[Paper]](https://arxiv.org/abs/2410.10563) [[Dataset]](https://huggingface.co/datasets/TIGER-Lab/MEGA-Bench) ![](https://img.shields.io/badge/Oct-2024-red) 

- **MMMU-Pro: A More Robust Multi-discipline Multimodal Understanding Benchmark**  [[Paper]](https://arxiv.org/abs/2409.02813) [[Dataset]](https://huggingface.co/datasets/MMMU/MMMU_Pro) ![](https://img.shields.io/badge/Sep-2024-red)

- **GAOKAO-MM: A Chinese Human-Level Benchmark for Multimodal Models Evaluation** [[Paper]](https://arxiv.org/abs/2402.15745) [[Dataset]](https://github.com/OpenMOSS/GAOKAO-MM) ![](https://img.shields.io/badge/Aug-2024-red) 

- **MLLM-CompBench: A Comparative Reasoning Benchmark for Multimodal LLMs**  [[Paper]](https://arxiv.org/abs/2407.16837) [[Dataset]](https://compbench.github.io/) ![](https://img.shields.io/badge/Jul-2024-red) 

- **M3CoT: A Novel Benchmark for Multi-Domain Multi-step Multi-modal Chain-of-Thought**  [[Paper]](https://arxiv.org/abs/2405.16473) [[Dataset]](https://huggingface.co/datasets/LightChen2333/M3CoT) ![](https://img.shields.io/badge/May-2024-red) 

- **MMT-Bench: A Comprehensive Multimodal Benchmark for Evaluating Large Vision-Language Models Towards Multitask AGI**  [[Paper]](https://arxiv.org/abs/2404.16006) [[Dataset]](https://huggingface.co/datasets/OpenGVLab/MMT-Bench) ![](https://img.shields.io/badge/Apr-2024-red)

- **Are We on the Right Way for Evaluating Large Vision-Language Models?**  [[Paper]](https://arxiv.org/abs/2403.20330) [[Dataset]](https://huggingface.co/datasets/Lin-Chen/MMStar) ![](https://img.shields.io/badge/Mar-2024-red)

- **Visual CoT: Advancing Multi-Modal Language Models with a Comprehensive Dataset and Benchmark for Chain-of-Thought Reasoning**  [[Paper]](https://arxiv.org/abs/2403.16999) [[Dataset]](https://huggingface.co/datasets/deepcs233/Visual-CoT) ![](https://img.shields.io/badge/Mar-2024-red)

- **CMMMU: A Chinese Massive Multi-discipline Multimodal Understanding Benchmark**  [[Paper]](https://arxiv.org/abs/2401.11944) [[Dataset]](https://huggingface.co/datasets/m-a-p/CMMMU) ![](https://img.shields.io/badge/Jan-2024-red) 

- **SEED-Bench-2: Benchmarking Multimodal Large Language Models**  [[Paper]](https://arxiv.org/abs/2311.17092) [[Dataset]](https://huggingface.co/datasets/AILab-CVC/SEED-Bench-2) ![](https://img.shields.io/badge/Nov-2023-red) 

- **MMMU: A Massive Multi-discipline Multimodal Understanding and Reasoning Benchmark for Expert AGI**  [[Paper]](https://arxiv.org/abs/2311.16502) [[Dataset]](https://huggingface.co/datasets/MMMU/MMMU) ![](https://img.shields.io/badge/Nov-2023-red) 


### ➗ Mathematical Reasoning

- **MATP-BENCH: Can MLLM Be a Good Automated Theorem Prover for Multimodal Problems?**  [[Paper]](https://arxiv.org/abs/2506.06034) [[Dataset]](https://github.com/Zhitao-He/MATPBench) ![](https://img.shields.io/badge/Jun-2025-red)

- **MMATH: A Multilingual Benchmark for Mathematical Reasoning**  [[Paper]](https://arxiv.org/abs/2505.19126) [[Dataset]](https://github.com/RUCAIBox/MMATH) ![](https://img.shields.io/badge/May-2025-red) 

- **MPBench: A Comprehensive Multimodal Reasoning Benchmark for Process Errors Identification**  [[Paper]](https://arxiv.org/abs/2503.12505) [[Dataset]](https://mpbench.github.io/) ![](https://img.shields.io/badge/Mar-2025-red) 
 
- **MV-MATH: Evaluating Multimodal Math Reasoning in Multi-Visual Contexts**  [[Paper]](https://arxiv.org/abs/2502.20808) [[Dataset]](https://github.com/eternal8080/MV-MATH) ![](https://img.shields.io/badge/Feb-2025-red)

- **MM-IQ: Benchmarking Human-Like Abstraction and Reasoning in Multimodal Models**  [[Paper]](https://arxiv.org/abs/2502.00698) [[Dataset]](https://github.com/AceCHQ/MMIQ) ![](https://img.shields.io/badge/Feb-2025-red) 

- **DynaMath: A Dynamic Visual Benchmark for Evaluating Mathematical Reasoning Robustness of Vision Language Models**  [[Paper]](https://arxiv.org/abs/2411.00836) [[Dataset]](https://github.com/DynaMath/DynaMath) ![](https://img.shields.io/badge/Oct-2024-red)

- **Is Your Model Really A Good Math Reasoner? Evaluating Mathematical Reasoning with Checklist**  [[Paper]](https://arxiv.org/abs/2407.08733) [[Dataset]](https://github.com/PremiLab-Math/MathCheck) ![](https://img.shields.io/badge/Oct-2024-red)

- **We-Math: Does Your Large Multimodal Model Achieve Human-like Mathematical Reasoning?**  [[Paper]](https://arxiv.org/abs/2407.01284) [[Dataset]](https://github.com/We-Math/We-Math) ![](https://img.shields.io/badge/Jul-2024-red) 

- **Math-LLaVA: Bootstrapping Mathematical Reasoning for Multimodal Large Language Models**  [[Paper]](https://arxiv.org/abs/2406.17294) [[Dataset]](https://github.com/HZQ950419/Math-LLaVA) ![](https://img.shields.io/badge/Jun-2024-red)

- **MM-MATH: Advancing Multimodal Math Evaluation with Process Evaluation and Fine-grained Classification**  [[Paper]](https://arxiv.org/abs/2404.05091) [[Dataset]](https://github.com/ZrrSkywalker/MathVerse) ![](https://img.shields.io/badge/Apr-2024-red) 

- **MathVerse: Does Your Multi-modal LLM Truly See the Diagrams in Visual Math Problems?**  [[Paper]](https://arxiv.org/abs/2403.14624) [[Dataset]](https://github.com/ZrrSkywalker/MathVerse) ![](https://img.shields.io/badge/Mar-2024-red)

- **NPHardEval4V: A Dynamic Reasoning Benchmark of Multimodal Large Language Models**  [[Paper]](https://arxiv.org/abs/2403.01777) [[Dataset]](https://github.com/lizhouf/NPHardEval4V) ![](https://img.shields.io/badge/Mar-2024-red) 

- **Measuring Multimodal Mathematical Reasoning with MATH-Vision Dataset**  [[Paper]](https://arxiv.org/abs/2402.14804) [[Dataset]](https://github.com/mathllm/MATH-V) ![](https://img.shields.io/badge/Feb-2024-red) 

- **OlympiadBench: A Challenging Benchmark for Promoting AGI with Olympiad-Level Bilingual Multimodal Scientific Problems**  [[Paper]](https://arxiv.org/abs/2402.14008) [[Dataset]](https://github.com/OpenBMB/OlympiadBench) ![](https://img.shields.io/badge/Feb-2024-red) 

- **MathVista: Evaluating Mathematical Reasoning of Foundation Models in Visual Contexts**  [[Paper]](https://arxiv.org/abs/2310.02255) [[Dataset]](https://github.com/lupantech/MathVista) ![](https://img.shields.io/badge/Oct-2023-red) 

- **Are Deep Neural Networks SMARTer than Second Graders?**  [[Paper]](https://arxiv.org/abs/2212.09993) [[Dataset]](https://smartdataset.github.io/smart101/) ![](https://img.shields.io/badge/Dec-2022-red)


### 🔬 Scientific Reasoning

- **Scientists' First Exam: Probing Cognitive Abilities of MLLM via Perception, Understanding, and Reasoning**  [[Paper]](https://www.arxiv.org/abs/2506.10521) [[Dataset]](https://huggingface.co/datasets/PrismaX/SFE) ![](https://img.shields.io/badge/Jun-2025-red) 

- **SciVerse: Unveiling the Knowledge Comprehension and Visual Reasoning of LMMs on Multi-modal Scientific Problems**  [[Paper]](https://arxiv.org/abs/2503.10627) [[Dataset]](https://huggingface.co/datasets/ZiyuG/SciVerse) ![](https://img.shields.io/badge/Mar-2025-red) 

- **VisScience: An Extensive Benchmark for Evaluating K12 Educational Multi-modal Scientific Reasoning**  [[Paper]](https://arxiv.org/abs/2409.13730) [[Dataset]](https://github.com/THUDM/VisScience) ![](https://img.shields.io/badge/Sep-2024-red)

- **SPIQA: A Dataset for Multimodal Question Answering on Scientific Papers**  [[Paper]](https://arxiv.org/abs/2407.09413) [[Dataset]](https://huggingface.co/datasets/google/spiqa) ![](https://img.shields.io/badge/Jul-2024-red)

- **OlympiadBench: A Challenging Benchmark for Promoting AGI with Olympiad-Level Bilingual Multimodal Scientific Problems**  [[Paper]](https://arxiv.org/abs/2402.14008) [[Dataset]](https://huggingface.co/datasets/Hothan/OlympiadBench) ![](https://img.shields.io/badge/Jun-2024-red) 

- **SceMQA: A Scientific College Entrance Level Multimodal Question Answering Benchmark**  [[Paper]](https://arxiv.org/abs/2402.05138) [[Dataset]](https://huggingface.co/datasets/Haozy/SceMQA-main/tree/main) ![](https://img.shields.io/badge/Feb-2024-red)

+ **SciGraphQA: A Large-Scale Synthetic Multi-Turn Question-Answering Dataset for Scientific Graphs**  [[Paper]](https://arxiv.org/abs/2308.03349) [[Dataset]](https://huggingface.co/datasets/alexshengzhili/SciCapInstructed-graph-only-qa) ![](https://img.shields.io/badge/Aug-2023-red)

- **Learn to Explain: Multimodal Reasoning via Thought Chains for Science Question Answering**  [[Paper]](https://arxiv.org/abs/2209.09513) [[Dataset]](https://scienceqa.github.io/) ![](https://img.shields.io/badge/Oct-2022-red) 

### 🧩 Logical Reasoning

+ **PUZZLEWORLD: A Benchmark for Multimodal, Open-Ended Reasoning in Puzzlehunts** [[Paper]](https://arxiv.org/abs/2506.06211) [[Dataset]](https://huggingface.co/datasets/hzli1202/PuzzleWorld) ![](https://img.shields.io/badge/Jun-2025-red)

+ **MME-Reasoning: A Comprehensive Benchmark for Logical Reasoning in MLLMs** [[Paper]](https://arxiv.org/abs/2505.21327) [[Dataset]](https://huggingface.co/datasets/U4R/MME-Reasoning) ![](https://img.shields.io/badge/May-2025-red)

+ **Reasoning-OCR: Can Large Multimodal Models Solve Complex Logical Reasoning Problems from OCR Cues?** [[Paper]](https://arxiv.org/abs/2505.12766) [[Dataset]](https://github.com/Hxyz-123/ReasoningOCR) ![](https://img.shields.io/badge/May-2025-red)

+ **VisuLogic: A Benchmark for Evaluating Visual Reasoning in Multi-modal Large Language Models** [[Paper]](https://arxiv.org/abs/2504.15279) [[Dataset]](https://huggingface.co/datasets/VisuLogic/VisuLogic) ![](https://img.shields.io/badge/Apr-2025-red)

+ **VisualPuzzles: Decoupling Multimodal Reasoning Evaluation from Domain Knowledge** [[Paper]](https://arxiv.org/abs/2504.10342) [[Dataset]](https://huggingface.co/datasets/neulab/VisualPuzzles) ![](https://img.shields.io/badge/Apr-2025-red)

+ **LogicVista: Multimodal LLM Logical Reasoning Benchmark in Visual Contexts** [[Paper]](https://arxiv.org/abs/2407.04973) [[Dataset]](https://github.com/Yijia-Xiao/LogicVista) ![](https://img.shields.io/badge/Jul-2024-red)

+ **MARVEL: Multidimensional Abstraction and Reasoning through Visual Evaluation and Learning** [[Paper]](https://arxiv.org/abs/2404.13591) [[Dataset]](https://huggingface.co/datasets/kianasun/MARVEL) ![](https://img.shields.io/badge/Apr-2024-red)

+ **PuzzleVQA: Diagnosing Multimodal Reasoning Challenges of Language Models with Abstract Visual Patterns** [[Paper]](https://arxiv.org/abs/2403.13315) [[Dataset]](https://huggingface.co/datasets/declare-lab/puzzlevqa) ![](https://img.shields.io/badge/Mar-2024-red)

+ **AlgoPuzzleVQA: Diagnosing Multimodal Reasoning Challenges of Language Models with Algorithmic Multimodal Puzzles** [[Paper]](https://aclanthology.org/2025.naacl-long.486/) [[Dataset]](https://github.com/declare-lab/LLM-PuzzleTest) ![](https://img.shields.io/badge/Mar-2024-red)

+ **Are deep neural networks SMARTer than second graders?** [[Paper]](https://arxiv.org/abs/2212.09993) [[Dataset]](https://smartdataset.github.io/smart101/) ![](https://img.shields.io/badge/Sep-2023-red)

+ **Lora: A logical reasoning augmented dataset for visual question answering** [[Paper]](https://openreview.net/forum?id=bW1uwPV3im) [[Dataset]](https://lora-vqa.github.io/) ![](https://img.shields.io/badge/Sep-2023-red)

+ **Multimodal Analogical Reasoning over Knowledge Graphs** [[Paper]](https://arxiv.org/abs/2210.00312) [[Dataset]](https://github.com/zjunlp/MKG_Analogy) ![](https://img.shields.io/badge/Oct-2022-red)

+ **RAVEN: A Dataset for Relational and Analogical Visual rEasoNing** [[Paper]](https://arxiv.org/abs/1903.02741) [[Dataset]](http://wellyzhang.github.io/project/raven.html) ![](https://img.shields.io/badge/Mar-2019-red)

### 🧭 Spatial Reasoning

+ **OmniSpatial: Towards Comprehensive Spatial Reasoning Benchmark for Vision Language Models** [[Paper]](https://arxiv.org/abs/2506.03135) [[Dataset]](https://huggingface.co/datasets/qizekun/OmniSpatial) ![](https://img.shields.io/badge/Jun-2025-red)

+ **Can MLLMs Guide Me Home? A Benchmark Study on Fine-Grained Visual Reasoning from Transit Maps** [[Paper]](https://arxiv.org/abs/2505.18675) [[Dataset]](https://huggingface.co/datasets/FSCCS/ReasonMap) ![](https://img.shields.io/badge/Jun-2025-red)

+ **LEGO-Puzzles: How Good Are MLLMs at Multi-Step Spatial Reasoning?** [[Paper]](https://arxiv.org/abs/2503.19990) [[Dataset]](https://huggingface.co/datasets/KexianTang/LEGO-Puzzles) ![](https://img.shields.io/badge/Jun-2025-red)

+ **Spatial457: A Diagnostic Benchmark for 6D Spatial Reasoning of Large Multimodal Models** [[Paper]](https://arxiv.org/abs/2502.08636) [[Dataset]](https://huggingface.co/datasets/RyanWW/Spatial457) ![](https://img.shields.io/badge/Jun-2025-red)

+ **STI-Bench: Are MLLMs Ready for Precise Spatial-Temporal World Understanding?** [[Paper]](https://arxiv.org/abs/2503.23765) [[Dataset]](https://huggingface.co/datasets/MINT-SJTU/STI-Bench) ![](https://img.shields.io/badge/May-2025-red)

+ **MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence** [[Paper]](https://arxiv.org/abs/2505.23764) [[Dataset]](https://huggingface.co/datasets/RunsenXu/MMSI-Bench) ![](https://img.shields.io/badge/May-2025-red)

+ **Multi-SpatialMLLM: Multi-Frame Spatial Understanding with Multi-Modal Large Language Models** [[Paper]](https://arxiv.org/abs/2505.17015) [[Dataset]](https://github.com/facebookresearch/Multi-SpatialMLLM?tab=readme-ov-file) ![](https://img.shields.io/badge/May-2025-red)

+ **3DSRBench: A Comprehensive 3D Spatial Reasoning Benchmark** [[Paper]](https://arxiv.org/abs/2412.07825) [[Dataset]](https://huggingface.co/datasets/ccvl/3DSRBench) ![](https://img.shields.io/badge/May-2025-red)

+ **V-STaR : Benchmarking Video-LLMs on Video Spatio-Temporal Reasoning** [[Paper]](https://arxiv.org/abs/2503.11495) [[Dataset]](https://huggingface.co/datasets/V-STaR-Bench/V-STaR) ![](https://img.shields.io/badge/Mar-2025-red)

+ **Thinking in Space: How Multimodal Large Language Models See, Remember, and Recall Spaces** [[Paper]](https://arxiv.org/abs/2412.14171) [[Dataset]](https://huggingface.co/datasets/nyu-visionx/VSI-Bench) ![](https://img.shields.io/badge/Dec-2024-red)

+ **Towards Foundation Models for 3D Vision: How Close Are We?** [[Paper]](https://arxiv.org/pdf/2410.10799) [[Dataset]](https://github.com/princeton-vl/UniQA-3D) ![](https://img.shields.io/badge/Dec-2024-red)

+ **Multi-modal Situated Reasoning in 3D Scenes** [[Paper]](https://arxiv.org/abs/2409.02389) [[Dataset]](https://msr3d.github.io/) ![](https://img.shields.io/badge/Nov-2024-red)

+ **SpatialRGPT: Grounded Spatial Reasoning in Vision Language Model** [[Paper]](https://arxiv.org/abs/2406.01584) [[Dataset]](https://huggingface.co/datasets/a8cheng/OpenSpatialDataset) ![](https://img.shields.io/badge/Oct-2024-red)

+ **V ∗ : Guided Visual Search as a Core Mechanism in Multimodal LLMs** [[Paper]](https://arxiv.org/abs/2312.14135) [[Dataset]](https://huggingface.co/datasets/craigwu/vstar_bench) ![](https://img.shields.io/badge/Dec-2023-red)

+ **What's "up" with vision-language models? Investigating their struggle with spatial reasoning** [[Paper]](https://arxiv.org/abs/2310.19785) [[Dataset]](https://github.com/amitakamath/whatsup_vlms) ![](https://img.shields.io/badge/Oct-2023-red)

+ **Are deep neural networks SMARTer than second graders?** [[Paper]](https://arxiv.org/abs/2212.09993) [[Dataset]](https://smartdataset.github.io/smart101/) ![](https://img.shields.io/badge/Sep-2023-red)

### ⏱️ Temporal Reasoning

+ **STI-Bench: Are MLLMs Ready for Precise Spatial-Temporal World Understanding?** [[Paper]](https://arxiv.org/abs/2503.23765) [[Dataset]](https://huggingface.co/datasets/MINT-SJTU/STI-Bench) ![](https://img.shields.io/badge/May-2025-red)

+ **V-STaR : Benchmarking Video-LLMs on Video Spatio-Temporal Reasoning** [[Paper]](https://arxiv.org/abs/2503.11495) [[Dataset]](https://huggingface.co/datasets/V-STaR-Bench/V-STaR) ![](https://img.shields.io/badge/Mar-2025-red)

+ **Lost in Time: A New Temporal Benchmark for VideoLLMs** [[Paper]](https://arxiv.org/abs/2410.07752) [[Dataset]](https://huggingface.co/datasets/FunAILab/TVBench) ![](https://img.shields.io/badge/Mar-2025-red)
  
+ **Mtbench: A multimodal time series benchmark for temporal reasoning and question answering** [[Paper]](https://arxiv.org/abs/2503.16858) [[Dataset]](https://github.com/Graph-and-Geometric-Learning/MTBench) ![](https://img.shields.io/badge/Mar-2025-red)

+ **Can Multimodal LLMs do Visual Temporal Understanding and Reasoning? The answer is No!** [[Paper]](https://arxiv.org/abs/2501.10674) [[Dataset]](https://huggingface.co/datasets/fazliimam/temporal-vqa) ![](https://img.shields.io/badge/Feb-2025-red)

+ **TOMATO: Assessing Visual Temporal Reasoning Capabilities in Multimodal Foundation Models** [[Paper]](https://arxiv.org/abs/2410.23266) [[Dataset]](https://huggingface.co/datasets/yale-nlp/TOMATO) ![](https://img.shields.io/badge/Oct-2024-red)

+ **VITATECS: A Diagnostic Dataset for Temporal Concept Understanding of Video-Language Models** [[Paper]](https://arxiv.org/abs/2311.17404) [[Dataset]](https://huggingface.co/datasets/lscpku/VITATECS) ![](https://img.shields.io/badge/Sep-2024-red)

+ **ReXTime: A Benchmark Suite for Reasoning-Across-Time in Videos** [[Paper]](https://arxiv.org/abs/2406.19392) [[Dataset]](https://huggingface.co/datasets/ReXTime/ReXTime) ![](https://img.shields.io/badge/Jul-2024-red)

+ **EgoSchema: A Diagnostic Benchmark for Very Long-form Video Language Understanding** [[Paper]](https://arxiv.org/abs/2308.09126) [[Dataset]](https://egoschema.github.io/) ![](https://img.shields.io/badge/Aug-2023-red)

### 📊 Chart Reasoning

+ **ChartX & ChartVLM: A Versatile Benchmark and Foundation Model for Complicated Chart Reasoning** [[Paper]](https://arxiv.org/abs/2402.12185) [[Dataset]](https://huggingface.co/datasets/U4R/ChartX/viewer) ![](https://img.shields.io/badge/Apr-2025-red)

+ **ChartQAPro: A More Diverse and Challenging Benchmark for Chart Question Answering** [[Paper]](https://arxiv.org/abs/2504.05506) [[Dataset]](https://huggingface.co/datasets/ahmed-masry/ChartQAPro) ![](https://img.shields.io/badge/Apr-2025-red)

+ **MultiChartQA: Benchmarking Vision-Language Models on Multi-Chart Problems** [[Paper]](https://arxiv.org/abs/2410.14179) [[Dataset]](https://github.com/Zivenzhu/Multi-chart-QA) ![](https://img.shields.io/badge/Feb-2025-red)

+ **ChartMimic: Evaluating LMM's Cross-Modal Reasoning Capability via Chart-to-Code Generation** [[Paper]](https://arxiv.org/pdf/2406.09961) [[Dataset]](https://huggingface.co/datasets/ChartMimic/ChartMimic) ![](https://img.shields.io/badge/Feb-2025-red)

+ **ChartBench: A Benchmark for Complex Visual Reasoning in Charts** [[Paper]](https://arxiv.org/abs/2312.15915) [[Dataset]](https://huggingface.co/datasets/SincereX/ChartBench) ![](https://img.shields.io/badge/Jun-2024-red)

+ **CharXiv: Charting Gaps in Realistic Chart Understanding in Multimodal LLMs** [[Paper]](https://arxiv.org/abs/2406.18521) [[Dataset]](https://huggingface.co/datasets/princeton-nlp/CharXiv) ![](https://img.shields.io/badge/Jun-2024-red)

+ **MMC: Advancing Multimodal Chart Understanding with Large-scale Instruction Tuning** [[Paper]](https://arxiv.org/abs/2311.10774) [[Dataset]](https://huggingface.co/datasets/xywang1/MMC) ![](https://img.shields.io/badge/Apr-2024-red)

+ **ChartQA: A Benchmark for Question Answering about Charts with Visual and Logical Reasoning** [[Paper]](https://arxiv.org/abs/2203.10244) [[Dataset]](https://huggingface.co/datasets/ahmed-masry/ChartQA) ![](https://img.shields.io/badge/Mar-2022-red)

### 🖼️ Multi-Image Reasoning

+ **Evaluating MLLMs with Multimodal Multi-image Reasoning Benchmark** [[Paper]](https://www.arxiv.org/abs/2506.04280) [[Dataset]](https://huggingface.co/datasets/HarrytheOrange/MMRB) ![](https://img.shields.io/badge/Jun-2025-red)



+ **MV-MATH: Evaluating Multimodal Math Reasoning in Multi-Visual Contexts** [[Paper]](https://arxiv.org/abs/2502.20808) [[Dataset]](https://huggingface.co/datasets/PeijieWang/MV-MATH) ![](https://img.shields.io/badge/May-2025-red)



+ **MLLM-CompBench: A Comparative Reasoning Benchmark for Multimodal LLMs** [[Paper]](https://arxiv.org/abs/2407.16837) [[Dataset]](https://compbench.github.io/) ![](https://img.shields.io/badge/Jan-2025-red)



+ **MANTIS: Interleaved Multi-Image Instruction Tuning** [[Paper]](https://arxiv.org/abs/2405.01483) [[Dataset]](https://huggingface.co/datasets/TIGER-Lab/Mantis-Eval) ![](https://img.shields.io/badge/Nov-2024-red)



+ **MEGA-Bench: Scaling Multimodal Evaluation to over 500 Real-World Tasks** [[Paper]](https://arxiv.org/abs/2410.10563) [[Dataset]](https://huggingface.co/datasets/TIGER-Lab/MEGA-Bench) ![](https://img.shields.io/badge/Nov-2024-red)

  

+ **MIBench: Evaluating Multimodal Large Language Models over Multiple Images** [[Paper]](https://arxiv.org/abs/2407.15272) [[Dataset]](https://huggingface.co/datasets/StarBottle/MIBench) ![](https://img.shields.io/badge/Oct-2024-red)



+ **MuirBench: A Comprehensive Benchmark for Robust Multi-image Understanding** [[Paper]](https://arxiv.org/abs/2406.09411) [[Dataset]](https://huggingface.co/datasets/MUIRBENCH/MUIRBENCH) ![](https://img.shields.io/badge/Jul-2024-red)



+ **Benchmarking Multi-Image Understanding in Vision and Language Models: Perception, Knowledge, Reasoning, and Multi-Hop Reasoning** [[Paper]](https://arxiv.org/abs/2406.12742) [[Dataset]](https://huggingface.co/datasets/VLLMs/MIRB) ![](https://img.shields.io/badge/Jun-2024-red)



+ **ReMI: A Dataset for Reasoning with Multiple Images** [[Paper]](https://arxiv.org/abs/2406.09175) [[Dataset]](https://huggingface.co/datasets/mehrankazemi/ReMI) ![](https://img.shields.io/badge/Jun-2024-red) 



+ **SEED-Bench-2: Benchmarking Multimodal Large Language Models** [[Paper]](https://arxiv.org/abs/2311.17092) [[Dataset]](https://huggingface.co/datasets/AILab-CVC/SEED-Bench-2) ![](https://img.shields.io/badge/Nov-2023-red)

### 🎥 Video Reasoning

+ **VideoVista: A Versatile Benchmark for Video Understanding and Reasoning** [[Paper]](https://arxiv.org/abs/2406.11303) [[Dataset]](https://huggingface.co/datasets/Uni-MoE/VideoVista) ![](https://img.shields.io/badge/Jun-2025-red)

+ **IntPhys 2: Benchmarking Intuitive Physics Understanding In Complex Synthetic Environments** [[Paper]](https://arxiv.org/abs/2506.09849) [[Dataset]](https://huggingface.co/datasets/facebook/IntPhys2) ![](https://img.shields.io/badge/Jun-2025-red)

+ **CausalVQA: A Physically Grounded Causal Reasoning Benchmark for Video Models** [[Paper]](https://arxiv.org/abs/2506.09943) [[Dataset]](https://github.com/facebookresearch/CausalVQA?tab=readme-ov-file) ![](https://img.shields.io/badge/Jun-2025-red)

+ **MMR-V: What's Left Unsaid? A Benchmark for Multimodal Deep Reasoning in Videos** [[Paper]](https://arxiv.org/abs/2506.04141) [[Dataset]](https://huggingface.co/datasets/JokerJan/MMR-VBench) ![](https://img.shields.io/badge/Jun-2025-red)

+ **VRBench: A Benchmark for Multi-Step Reasoning in Long Narrative Videos** [[Paper]](https://arxiv.org/abs/2506.10857) [[Dataset]](https://huggingface.co/datasets/OpenGVLab/VRBench) ![](https://img.shields.io/badge/Jun-2025-red)

+ **SIV-Bench: A Video Benchmark for Social Interaction Understanding and Reasoning** [[Paper]](https://arxiv.org/abs/2506.05425) [[Dataset]](https://huggingface.co/datasets/Fancylalala/SIV-Bench) ![](https://img.shields.io/badge/Jun-2025-red)


+ **VideoMathQA: Benchmarking Mathematical Reasoning via Multimodal Understanding in Videos** [[Paper]](https://arxiv.org/abs/2506.05349) [[Dataset]](https://huggingface.co/datasets/MBZUAI/VideoMathQA) ![](https://img.shields.io/badge/Jun-2025-red)

+ **MORSE-500: A Programmatically Controllable Video Benchmark to Stress-Test Multimodal Reasoning** [[Paper]](https://arxiv.org/abs/2506.05523#:~:text=We%20introduce%20MORSE-500%20%28Multimodal%20Reasoning%20Stress-test%20Environment%29%2C%20a,with%20embedded%20questions%20spanning%20six%20complementary%20reasoning%20categories.) [[Dataset]](https://huggingface.co/datasets/video-reasoning/morse-500) ![](https://img.shields.io/badge/Jun-2025-red)

+ **Exploring the Effect of Reinforcement Learning on Video Understanding: Insights from SEED-Bench-R1** [[Paper]](https://arxiv.org/abs/2503.24376) [[Dataset]](https://huggingface.co/datasets/TencentARC/SEED-Bench-R1) ![](https://img.shields.io/badge/May-2025-red)

+ **VideoReasonBench: Can MLLMs Perform Vision-Centric Complex Video Reasoning?** [[Paper]](https://arxiv.org/abs/2505.23359) [[Dataset]](https://huggingface.co/datasets/lyx97/reasoning_videos) ![](https://img.shields.io/badge/May-2025-red)


+ **MINERVA: Evaluating Complex Video Reasoning** [[Paper]](https://arxiv.org/abs/2505.00681) [[Dataset]](https://github.com/google-deepmind/neptune?tab=readme-ov-file#minerva) ![](https://img.shields.io/badge/May-2025-red)

+ **Video-Holmes: Can MLLM Think Like Holmes for Complex Video Reasoning?** [[Paper]](https://arxiv.org/abs/2505.21374) [[Dataset]](https://huggingface.co/datasets/TencentARC/Video-Holmes) ![](https://img.shields.io/badge/May-2025-red)


+ **VCR-Bench: A Comprehensive Evaluation Framework for Video Chain-of-Thought Reasoning** [[Paper]](https://arxiv.org/abs/2504.07956) [[Dataset]](https://huggingface.co/datasets/VLM-Reasoning/VCR-Bench) ![](https://img.shields.io/badge/Apr-2025-red)

+ **Video-MMLU: A Massive Multi-Discipline Lecture Understanding Benchmark** [[Paper]](https://arxiv.org/abs/2504.14693) [[Dataset]](https://huggingface.co/datasets/Enxin/Video-MMLU) ![](https://img.shields.io/badge/Apr-2025-red)

+ **IV-Bench: A Benchmark for Image-Grounded Video Perception and Reasoning in Multimodal LLMs** [[Paper]](https://arxiv.org/abs/2504.15415) [[Dataset]](https://huggingface.co/datasets/m-a-p/IV-Bench) ![](https://img.shields.io/badge/Apr-2025-red)

+ **Video-MMMU: Evaluating Knowledge Acquisition from Multi-Discipline Professional Videos** [[Paper]](https://arxiv.org/abs/2501.13826) [[Dataset]](https://huggingface.co/datasets/lmms-lab/VideoMMMU) ![](https://img.shields.io/badge/Jan-2025-red)

+ **MMVU: Measuring Expert-Level Multi-Discipline Video Understanding** [[Paper]](https://arxiv.org/abs/2501.12380#:~:text=We%20introduce%20MMVU%2C%20a%20comprehensive%20expert-level%2C%20multi-discipline,benchmark%20for%20evaluating%20foundation%20models%20in%20video%20understanding.) [[Dataset]](https://huggingface.co/datasets/yale-nlp/MMVU) ![](https://img.shields.io/badge/Jan-2025-red)


+ **VCBench: A Controllable Benchmark for Symbolic and Abstract Challenges in Video Cognition** [[Paper]](https://arxiv.org/abs/2411.09105) [[Dataset]](https://arxiv.org/abs/2411.09105) ![](https://img.shields.io/badge/Nov-2024-red)

+ **VideoCoT: A Video Chain-of-Thought Dataset with Active Annotation Tool** [[Paper]](https://arxiv.org/abs/2407.05355) [[Dataset]](https://arxiv.org/abs/2407.05355) ![](https://img.shields.io/badge/Jul-2024-red)

+ **Longvideobench: A benchmark for long-context interleaved video-language understanding** [[Paper]](https://arxiv.org/abs/2407.15754) [[Dataset]](https://huggingface.co/datasets/longvideobench/LongVideoBench) ![](https://img.shields.io/badge/Jul-2024-red)



+ **ReXTime: A Benchmark Suite for Reasoning-Across-Time in Videos** [[Paper]](https://arxiv.org/abs/2406.19392) [[Dataset]](https://huggingface.co/datasets/ReXTime/ReXTime) ![](https://img.shields.io/badge/Jun-2024-red)


+ **MMWorld: Towards Multi-discipline Multi-faceted World Model Evaluation in Videos** [[Paper]](https://arxiv.org/abs/2406.08407) [[Dataset]](https://huggingface.co/datasets/Xuehai/MMWorld) ![](https://img.shields.io/badge/Jun-2024-red)


+ **Lvbench: An extreme long video understanding benchmark** [[Paper]](https://arxiv.org/abs/2406.08035) [[Dataset]](https://huggingface.co/datasets/THUDM/LVBench) ![](https://img.shields.io/badge/Jun-2024-red)

+ **SOK-Bench: A Situated Video Reasoning Benchmark with Aligned Open-World Knowledge** [[Paper]](https://arxiv.org/abs/2405.09713) [[Dataset]](https://bobbywu.com/SOKBench/) ![](https://img.shields.io/badge/May-2024-red)

+ **CausalChaos! Dataset for Comprehensive Causal Action Question Answering Over Longer Causal Chains Grounded in Dynamic Visual Scenes** [[Paper]](https://arxiv.org/abs/2404.01299#:~:text=To%20address%20this%20gap%2C%20we%20capitalize%20on%20the,upon%20the%20iconic%20%22Tom%20and%20Jerry%22%20cartoon%20series.) [[Dataset]](https://github.com/LUNAProject22/CausalChaos) ![](https://img.shields.io/badge/Apr-2024-red)


### 🔊 Audio Reasoning

+ **MMAR: A Challenging Benchmark for Deep Reasoning in Speech, Audio, Music, and Their Mix** [[Paper]](https://arxiv.org/abs/2505.13032) [[Dataset]](https://huggingface.co/datasets/BoJack/MMAR) ![](https://img.shields.io/badge/May-2025-red)

+ **MAVERIX: Multimodal Audio-Visual Evaluation Reasoning IndeX** [[Paper]](https://arxiv.org/abs/2503.21699) [[Dataset]](https://maverix-benchmark.github.io/) ![](https://img.shields.io/badge/Mar-2025-red)

+ **AVTrustBench: Assessing and Enhancing Reliability and Robustness in Audio-Visual LLMs** [[Paper]](https://arxiv.org/abs/2501.02135)  ![](https://img.shields.io/badge/Jan-2025-red)

+ **MMAU: A Massive Multi-Task Audio Understanding and Reasoning Benchmark** [[Paper]](https://arxiv.org/abs/2410.19168) [[Dataset]](https://github.com/Sakshi113/mmau) ![](https://img.shields.io/badge/Oct-2024-red)

+ **MuChoMusic: Evaluating Music Understanding in Multimodal Audio-Language Models** [[Paper]](https://arxiv.org/abs/2408.01337) [[Dataset]](https://zenodo.org/records/12709974) ![](https://img.shields.io/badge/Aug-2024-red)


### 🎨 Text-to-Image Reasoning

+ **WorldPrediction: A Benchmark for High-level World Modeling and Long-horizon Procedural Planning** [[Paper]](https://arxiv.org/abs/2506.04363) ![](https://img.shields.io/badge/Jun-2025-red)

+ **KRIS‑Bench: Benchmarking Next‑Level Intelligent Image Editing Models** [[Paper]](https://arxiv.org/abs/2505.16707) ![](https://img.shields.io/badge/May-2025-red)

+ **CompAlign: Improving Compositional Text-to-Image Generation with a Complex Benchmark and Fine-Grained Feedback** [[Paper]](https://arxiv.org/abs/2505.11178) [[Dataset]](https://huggingface.co/datasets/MMMGBench/MMMG) ![](https://img.shields.io/badge/May-2025-red)

- **RIS‑Bench: Benchmarking Next‑Level Intelligent Image Editing Models** [[Paper]](https://arxiv.org/abs/2505.16707) ![](https://img.shields.io/badge/May-2025-red)

+ **GPT-ImgEval: A Comprehensive Benchmark for Diagnosing GPT4o in Image Generation** [[Paper]](https://arxiv.org/abs/2504.02782) [[Dataset]](https://github.com/PicoTrex/GPT-ImgEval) ![](https://img.shields.io/badge/May-2025-red)

+ **WorldScore: A Unified Evaluation Benchmark for World Generation**  [[Paper]](https://arxiv.org/abs/2504.00983) [[Dataset]](https://github.com/haoyi-duan/WorldScore) ![](https://img.shields.io/badge/Apr-2025-red)

- **T2I‑CompBench++: An Enhanced and Comprehensive Benchmark for Compositional Text‑to‑Image Generation** [[Paper]](https://arxiv.org/abs/2307.06350) ![](https://img.shields.io/badge/Mar-2025-red)

- **WISE: A World Knowledge-Informed Semantic Evaluation for Text-to-Image Generation** [[Paper]](https://arxiv.org/abs/2503.07265) ![](https://img.shields.io/badge/Mar-2025-red)

+ **WorldModelBench: Judging Video Generation Models As World Models** [[Paper]](https://arxiv.org/abs/2502.20694) [[Dataset]](https://worldmodelbench-team.github.io/) ![](https://img.shields.io/badge/Feb-2025-red)

- **Commonsense-T2I Challenge: Can Text-to-Image Generation Models Understand Commonsense?** [[Paper]](https://arxiv.org/abs/2406.07546) ![](https://img.shields.io/badge/Jun-2024-red)

+ **Can MLLMs Perform Text-to-Image In-Context Learning?** [[Paper]](https://arxiv.org/abs/2402.01293) [[Dataset]](https://github.com/UW-Madison-Lee-Lab/CoBSAT?tab=readme-ov-file) ![](https://img.shields.io/badge/Feb-2024-red)


 
### 🔀 Modal-Interleaved Reasoning

+ **ViC-Bench: Benchmarking Visual-Interleaved Chain-of-Thought Capability in MLLMs with Free-Style Intermediate State Representations** [[Paper]](https://arxiv.org/abs/2505.14404) [[Dataset]](https://huggingface.co/datasets/meituan/ViC-Bench) ![](https://img.shields.io/badge/May-2025-red)

+ **On Path to Multimodal Generalist: General-Level and General-Bench** [[Paper]](https://arxiv.org/abs/2505.04620) [[Dataset]](https://github.com/path2generalist/General-Level) ![](https://img.shields.io/badge/May-2025-red)

+ **RBench-V: A Primary Assessment for Visual Reasoning Models with Multi-modal Outputs** [[Paper]](https://arxiv.org/abs/2505.16770) [[Dataset]](https://github.com/CHEN-Xinsheng/VLMEvalKit_RBench-V) ![](https://img.shields.io/badge/May-2025-red)

+ **PointArena: Probing Multimodal Grounding Through Language-Guided Pointing**  [[Paper]](https://arxiv.org/abs/2505.09990) [[Dataset]](https://github.com/pointarena/pointarena) ![](https://img.shields.io/badge/May-2025-red)

+ **Can MLLMs Guide Me Home? A Benchmark Study on Fine-Grained Visual Reasoning from Transit Maps**  [[Paper]](https://arxiv.org/abs/2505.18675) [[Dataset]](https://github.com/fscdc/ReasonMap) ![](https://img.shields.io/badge/May-2025-red)

+ **PhyX: Does Your Model Have the "Wits" for Physical Reasoning?**  [[Paper]](https://arxiv.org/abs/2505.15929) [[Dataset]](https://github.com/NastyMarcus/PhyX) ![](https://img.shields.io/badge/May-2025-red)

+ **MME-Unify: A Comprehensive Benchmark for Unified Multimodal Understanding and Generation Models**  [[Paper]](https://arxiv.org/abs/2504.03641) [[Dataset]](https://github.com/MME-Benchmarks/MME-Unify) ![](https://img.shields.io/badge/Apr-2025-red)

+ **CrossWordBench: Evaluating the Reasoning Capabilities of LLMs and LVLMs with Controllable Puzzle Generation**  [[Paper]](https://arxiv.org/abs/2504.00043) [[Dataset]](https://github.com/SeanLeng1/CrossWordBench) ![](https://img.shields.io/badge/Mar-2025-red)

+ **CoMT: A Novel Benchmark for Chain of Multi-modal Thought on Large Vision-Language Models** [[Paper]](https://arxiv.org/abs/2412.12932) [[Dataset]](https://huggingface.co/datasets/czh-up/comt) ![](https://img.shields.io/badge/Dec-2024-red)

+ **ARC Prize 2024: Technical Report**  [[Paper]](https://arxiv.org/abs/2412.04604) [[Dataset]](https://arxiv.org/abs/2412.04604) ![](https://img.shields.io/badge/Dec-2024-red)

+ **Vgbench: Evaluating large language models on vector graphics understanding and generation**  [[Paper]](https://arxiv.org/abs/2407.10972) [[Dataset]](https://github.com/vgbench/VGBench) ![](https://img.shields.io/badge/Jul-2024-red)

+ **M3CoT: A Novel Benchmark for Multi-Domain Multi-step Multi-modal Chain-of-Thought**  [[Paper]](https://arxiv.org/abs/2405.16473v1) [[Dataset]](https://github.com/LightChen233/M3CoT) ![](https://img.shields.io/badge/May-2024-red)

+ **m&m's: A Benchmark to Evaluate Tool-Use for multi-step multi-modal Tasks**  [[Paper]](https://arxiv.org/abs/2403.11085) [[Dataset]](https://github.com/RAIVNLab/mnms) ![](https://img.shields.io/badge/Mar-2024-red)

+ **A Cognitive Evaluation Benchmark of Image Reasoning and Description for Large Vision-Language Models**  [[Paper]](https://arxiv.org/abs/2402.18409) [[Dataset]](https://github.com/X-LANCE/CogBench) ![](https://img.shields.io/badge/Feb-2024-red)

+ **OCR-Reasoning Benchmark: Unveiling the True Capabilities of MLLMs in Complex Text-Rich Image Reasoning** [[Paper]](https://arxiv.org/abs/2505.17163) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-OCR_Reasoning-brightgreen) ![](https://img.shields.io/badge/Method-Evaluation-brown)

## Application

+ **Mobile-R1: Towards Interactive Reinforcement Learning for VLM-Based Mobile Agent via Task-Level Rewards** [[Paper]](https://arxiv.org/abs/2506.20332) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **AgentCPM-GUI: Building Mobile-Use Agents with Reinforcement Fine-Tuning** [[Paper]](https://arxiv.org/abs/2506.01391) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **Look Before You Leap: A GUI-Critic-R1 Model for Pre-Operative Error Diagnosis in GUI Automation** [[Paper]](https://arxiv.org/abs/2506.04614) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **Group-in-Group Policy Optimization for LLM Agent Training** [[Paper]](https://arxiv.org/abs/2505.10978) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **ARPO:End-to-End Policy Optimization for GUI Agents with Experience Replay** [[Paper]](https://arxiv.org/abs/2505.16282) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **WebAgent-R1: Training Web Agents via End-to-End Multi-Turn Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.16421) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **GUI-G1: Understanding R1-Zero-Like Training for Visual Grounding in GUI Agents** [[Paper]](https://arxiv.org/abs/2505.15810) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **InfiGUI-R1: Advancing Multimodal GUI Agents from Reactive Actors to Deliberative Reasoners** [[Paper]](https://arxiv.org/abs/2504.14239) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **GUI-R1 : A Generalist R1-Style Vision-Language Action Model For GUI Agents** [[Paper]](https://arxiv.org/abs/2504.10458) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **UI-R1: Enhancing Efficient Action Prediction of GUI Agents by Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2503.21620) ![](https://img.shields.io/badge/Mar-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **UI-TARS: Pioneering Automated GUI Interaction with Native Agents** [[Paper]](https://arxiv.org/abs/2501.12326) ![](https://img.shields.io/badge/Jan-2025-red) ![](https://img.shields.io/badge/Task-GUI-brightgreen)

+ **Play to Generalize: Learning to Reason Through Game Play** [[Paper]](https://arxiv.org/abs/2506.08011) ![](https://img.shields.io/badge/Jun-2025-red) ![](https://img.shields.io/badge/Task-GAME-brightgreen)

+ **Visual Planning: Let's Think Only with Images** [[Paper]](https://arxiv.org/abs/2505.11409) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-GAME-brightgreen)

+ **G1: Bootstrapping Perception and Reasoning Abilities of Vision-Language Model via Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2505.13426) ![](https://img.shields.io/badge/May-2025-red) ![](https://img.shields.io/badge/Task-GAME-brightgreen)

+ **RAGEN: Understanding Self-Evolution in LLM Agents via Multi-Turn Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2504.20073) ![](https://img.shields.io/badge/Apr-2025-red) ![](https://img.shields.io/badge/Task-GAME-brightgreen)

+ **Natural Language Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2411.14251) ![](https://img.shields.io/badge/Nov-2024-red) ![](https://img.shields.io/badge/Task-GAME-brightgreen)

## 🗂️ Survey

- **Reinforcement Fine-Tuning Powers Reasoning Capability of Multimodal Large Language Models**  [[Paper]](https://arxiv.org/abs/2505.18536) ![](https://img.shields.io/badge/May-2025-red)

- **Perception, Reason, Think, and Plan: A Survey on Large Multimodal Reasoning Models**  [[Paper]](https://arxiv.org/abs/2505.04921) ![](https://img.shields.io/badge/May-2025-red)

- **Reinforced MLLM: A Survey on RL-Based Reasoning in Multimodal Large Language Models**  [[Paper]](https://arxiv.org/abs/2504.21277) ![](https://img.shields.io/badge/Apr-2025-red)

- **A Survey of Efficient Reasoning for Large Reasoning Models: Language, Multimodality, and Beyond**  [[Paper]](https://arxiv.org/abs/2503.21614) ![](https://img.shields.io/badge/Mar-2025-red)

- **Mind with Eyes: from Language Reasoning to Multimodal Reasoning**  [[Paper]](https://arxiv.org/abs/2503.18071) ![](https://img.shields.io/badge/Mar-2025-red)

- **Multimodal Chain-of-Thought Reasoning: A Comprehensive Survey**  [[Paper]](https://arxiv.org/abs/2503.12605) ![](https://img.shields.io/badge/Mar-2025-red)

- **Towards Reasoning Era: A Survey of Long Chain-of-Thought for Reasoning Large Language Models**  [[Paper]](https://arxiv.org/abs/2503.09567) ![](https://img.shields.io/badge/Mar-2025-red)

- **From System 1 to System 2: A Survey of Reasoning Large Language Models**  [[Paper]](https://arxiv.org/abs/2502.17419) ![](https://img.shields.io/badge/Feb-2025-red)
  
- **MME-Survey: A Comprehensive Survey on Evaluation of Multimodal LLMs**  [[Paper]](https://arxiv.org/abs/2411.15296) ![](https://img.shields.io/badge/Nov-2024-red)

- **Exploring the Reasoning Abilities of Multimodal Large Language Models (MLLMs): A Comprehensive Survey on Emerging Trends in Multimodal Reasoning** [[Paper]](https://arxiv.org/abs/2401.06805) ![](https://img.shields.io/badge/Jan-2024-red)
