# Awesome-Vision-for-Dementia [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, chronologically sorted Awesome List of peer-reviewed papers, preprints, benchmarks, datasets, and open-source repositories advancing **vision-based dementia research** across Alzheimer's disease (AD), vascular dementia (VaD), frontotemporal dementia (FTD), dementia with Lewy bodies (DLB), and mild cognitive impairment (MCI).

> **Clinical Scope Note:** Computer vision, multimodal vision-language models (VLMs/MLLMs), AR/VR systems, and brain-inspired AI **do not replace clinical cures or disease-modifying pharmacotherapy**. Instead, they augment early non-invasive screening, objective longitudinal monitoring, non-pharmacological rehabilitation and caregiver support, modifiable risk stratification, and bidirectional research between human neurodegeneration and artificial cognition.

**Last Updated:** December 22, 2026

## Table of Contents

* [1. Detection & Early Screening](#1-detection--early-screening)
* [2. Recognition, Assessment & Longitudinal Monitoring](#2-recognition-assessment--longitudinal-monitoring)
* [3. Care, Rehabilitation, Cognitive Support & Therapeutic Interventions](#3-care-rehabilitation-cognitive-support--therapeutic-interventions)
* [4. Prevention, Risk Forecasting & Cognitive Reserve](#4-prevention-risk-forecasting--cognitive-reserve)
* [5. VLMs, Better VQAs & Brain-Inspired / AI Cognition for Dementia](#5-vlms-better-vqas--brain-inspired--ai-cognition-for-dementia)
* [Key Vision-Based Dementia Datasets & Benchmarks](#key-vision-based-dementia-datasets--benchmarks)
* [Surveys & Reviews](#surveys--reviews)
* [Open-Source Repositories](#open-source-repositories)

---

## 1. Detection & Early Screening

*Entries sorted strictly descending from most recent to oldest.*

* [Video-based gait analysis for assessing Alzheimer's disease and dementia with Lewy bodies](https://arxiv.org/html/2612.30831v1) *(arXiv, Dec 2026)* `[Video/Gait]` `[AD/DLB]` — Applies video-based gait analysis to differentiate and assess Alzheimer's disease and dementia with Lewy bodies.
* [A MRI-PET Fusion Network for Alzheimer's Disease Classification](https://arxiv.org/html/2609.34520v1) *(arXiv, Sep 2026)* `[Neuroimaging]` `[MRI/PET]` — Six-stream VGG16-BN fusion over tri-planar ADNI MRI and FDG-PET slices introducing control-anchored causal validation, shortcut controls, permutation nulls, and ROI ablation. \[[Code](https://github.com/saeed5959/ad)\]
* [Structural Face AOI-Guided Eye-Gaze Track Representation](https://arxiv.org/html/2608.29289v1) *(arXiv, Aug 2026)* `[Eye-Tracking]` — Proposes structural face Area-of-Interest (AOI) guided eye-gaze track representations for non-invasive cognitive impairment screening.
* [A continually expandable foundation model for brain MRI (Alcmaeon)](https://arxiv.org/html/2608.08319v1) *(arXiv, Aug 2026)* `[Neuroimaging]` `[Foundation Model]` — Introduces a continually expandable brain MRI foundation model evaluated across reconstruction, Alzheimer's progression classification, and cross-modal synthesis.
* [Learning Sparse Latent Predictive Foundation Model for Multimodal Brain MRI (Neuro-JEPA)](https://arxiv.org/html/2606.14957v1) *(arXiv, Jun 2026)* `[Neuroimaging]` `[Foundation Model]` — Pretrained on 1.55M multimodal MRI scans (T1w, T2w, FLAIR) across 428,647 studies, outperforming frontier neuroimaging foundation models including BrainIAC, VoCo, and NeuroVFM.
* [Geometric Insights from Cube Copying and Cognitive Assessments](https://arxiv.org/html/2512.16184v2) *(arXiv v2, Jun 2026; v1 Dec 2025)* `[Drawing/Visuospatial]` `[GNN]` — Models digitized cube-copying drawings as graphs for interpretable, non-invasive, and scalable Alzheimer's disease screening.
* [OphMAE: Bridging Volumetric and Planar Imaging with a Retinal Foundation Model](https://arxiv.org/html/2605.02714v1) *(arXiv, May 2026)* `[Retinal]` `[OCT]` `[Foundation Model]` — Pretrains and benchmarks multimodal volumetric/planar retinal foundation models over 232,215 OCT scans from 40,956 patients alongside RETFound, OCTCube, and VisionFM.
* [A novel eye-tracking digital marker outperforms plasma biomarkers in diagnosing cognitive impairment](https://pmc.ncbi.nlm.nih.gov/articles/PMC12967584/) *(Alzheimer's & Dementia, Mar 2026)* `[Eye-Tracking]` `[Biomarker]` — Digital eye-tracking panel achieved AUC 0.865 separating cognitively impaired from unimpaired adults, outperforming plasma Aβ42/40, p-Tau217, GFAP, and NfL with strong tau correlations.
* [Dementia Detection via Retinal Hyperspectral Imaging and Deep Learning](https://pmc.ncbi.nlm.nih.gov/articles/PMC12730061/) *(PMC, Dec 2025)* `[Retinal]` `[Hyperspectral]` — Demonstrates that retinal hyperspectral reflectance features significantly improve CNN sensitivity in detecting early-stage cognitive impairment versus normal aging.
* [Alzheimer's Disease Classification using Retinal OCT](https://arxiv.org/html/2503.11511v2) *(arXiv v2, Aug 2025)* `[Retinal]` `[OCT]` — Evaluates Swin Transformer and deep learning architectures with segmentation and CAM attribution on the retinal OCT Dryad dataset for AD classification.
* [An Explainable Transformer Model for Alzheimer's Disease Detection from Retinal OCT (Retformer)](https://arxiv.org/html/2507.04259v1) *(arXiv, Jul 2025)* `[Retinal]` `[OCT]` `[ViT]` — Trains a lightweight explainable transformer from scratch on retinal OCT images (RNFL, macular volume, subfoveal choroid), outperforming benchmarks by up to 11%.
* [Deep learning reveals pathology-confirmed neuroimaging signatures in Alzheimer's, vascular and Lewy body dementias](https://pmc.ncbi.nlm.nih.gov/articles/PMC12129746/) *(PMC, May 2025)* `[Neuroimaging]` `[AD/VaD/LBD]` — Multi-label deep learning framework on antemortem MRI uncovering distinct pathology-confirmed signatures for AD, VaD, and DLB, externally validated on ADNI.
* [Using Deep Learning Neural Networks to Improve Dementia Detection: Automating Coding of the Clock-Drawing Test](https://pubmed.ncbi.nlm.nih.gov/39483868/) *(Research Square / PubMed, Oct 2024)* `[Drawing/CDT]` — Automates coding of the Clock-Drawing Test using deep learning neural networks to scale community dementia screening.
* [OCTCube-M: A 3D multimodal optical coherence tomography foundation model for retinal and systemic diseases with cross-cohort and cross-device validation](https://arxiv.org/abs/2408.11227) *(arXiv, Aug 2024)* `[Retinal]` `[OCT]` `[Foundation Model]` — 3D multimodal OCT foundation model integrating OCT and complementary retinal modalities with cross-cohort and cross-device validation.
* [AI-based differential diagnosis of dementia etiologies on multimodal data](https://pmc.ncbi.nlm.nih.gov/articles/PMC10996713/) *(Nature Medicine / medRxiv PMC, Mar 2024)* `[Neuroimaging]` `[Multimodal]` `[AD/FTD/VaD/LBD]` — Multimodal AI framework performing differential diagnosis across diverse dementia etiologies (including AD, FTD, vascular dementia, and NPH) across multiple cohorts.
* [Video-Based Gait Analysis for Assessing Alzheimer's Disease and Dementia with Lewy Bodies](https://www.springerprofessional.de/en/video-based-gait-analysis-for-assessing-alzheimer-s-disease-and-/26223842) *(Springer, 2024)* `[Video/Gait]` `[AD/DLB]` — Extracts 3D skeleton gait features from monocular video for AD and DLB evaluation and care-robot integration. \[[Code & Dataset](https://github.com/lisqzqng/Video-based-gait-analysis-for-dementia)\]
* [A foundation model for generalizable disease detection from retinal images (RETFound)](https://pubmed.ncbi.nlm.nih.gov/37704728/) *(Nature, Sep 2023)* `[Retinal]` `[Foundation Model]` — Self-supervised foundation model pretrained on 1.6M unlabeled retinal images enabling label-efficient detection of ocular and systemic neurodegenerative diseases. \[[Code](https://github.com/openmedlab/RETFound_MAE)\]
* [A deep learning model for detection of Alzheimer's disease based on retinal photographs: a retrospective, multicentre case-control study](https://www.researchgate.net/publication/364081154_A_deep_learning_model_for_detection_of_Alzheimer's_disease_based_on_retinal_photographs_a_retrospective_multicentre_case-control_study) *(The Lancet Digital Health, Sep 2022)* `[Retinal]` `[Fundus]` — Landmark bilateral EfficientNet-b2 model evaluated on 12,949 fundus photos across 11 studies (79.6%–92.1% external test accuracy; 80.6%–89.3% amyloid-β discrimination).
* [Multimodal deep learning for Alzheimer's disease dementia assessment](https://pubmed.ncbi.nlm.nih.gov/35725739/) *(Nature Communications, Jun 2022)* `[Neuroimaging]` `[Multimodal]` — Fuses structural MRI with demographics, medical history, and cognitive scores for interpretable Alzheimer's dementia assessment.

---

## 2. Recognition, Assessment & Longitudinal Monitoring

*Entries sorted strictly descending from most recent to oldest.*

* [Task-Centric Multimodal Learning for Cognitive Impairment Detection](https://arxiv.org/html/2610.20906v2) *(arXiv v2, Oct 2026)* `[Video/Facial]` `[Multimodal]` — Combines video-derived facial emotion patterns and Action Units (AUs) with audio and text from casual interactions to distinguish MCI from cognitively healthy controls.
* [DementiaCare-Bench: A Modality-Validated Video Benchmark](https://arxiv.org/html/2609.12929v1) *(arXiv, Sep 2026)* `[Video/BPSD]` `[VLM]` `[Benchmark]` — Evaluates video-language understanding across 94 clips and 2,023 questions spanning 9 BPSD categories (agitation, wandering, care resistance), triggers, and clinical reasoning.
* [Deep learning to predict future cognitive decline: a multimodal approach using brain MRI and clinical data](https://pmc.ncbi.nlm.nih.gov/articles/PMC12913073/) *(PMC, 2026)* `[Neuroimaging]` `[Longitudinal]` — Compares multimodal deep learning architectures fusing structural brain MRI and clinical variables to forecast longitudinal clinical dementia rating (CDR) progression.
* [Human-Centered Ambient and Wearable Sensing for Automated Dementia Care](https://arxiv.org/html/2603.05516v1) *(arXiv, Jan 2026)* `[Ambient/Video]` `[Monitoring]` — Examines passive, privacy-preserving ambient sensing (including low-resolution depth cameras and range-Doppler gait/sleep monitoring) for continuous tracking of agitation and wandering.
* [Artificial intelligence for pain assessment via facial expression](https://www.explorationpub.com/uploads/Article/A1001370/1001370.pdf) *(Exploration, Nov 2025)* `[Facial/Pain]` — Analyzes multimodal facial-expression AI pipelines for objective pain assessment in vulnerable populations including older adults with dementia.
* [Automated pain detection using facial expression in adult patients](https://pmc.ncbi.nlm.nih.gov/articles/PMC12008390/) *(PMC, Apr 2025)* `[Facial/Pain]` — Applies deep learning and FACS representations to automate facial pain detection for patients unable to self-report reliably.
* [Brain-JEPA: Brain Dynamics Foundation Model with Gradient Positioning and Spatiotemporal Masking](https://arxiv.org/html/2409.19407v1) *(arXiv, Sep 2024)* `[Neuroimaging]` `[Foundation Model]` — Latent-space JEPA foundation model for fMRI dynamics using gradient positioning and spatiotemporal masking to model functional brain states.
* [Unsupervised Deep Learning to Detect Agitation From Videos in People With Dementia](https://www.researchgate.net/publication/357920262_Unsupervised_Deep_Learning_to_Detect_Agitation_From_Videos_in_People_With_Dementia) *(IEEE Access, Jan 2022)* `[Video/BPSD]` `[Anomaly Detection]` — Trains a spatio-temporal convolutional autoencoder on 35 hours of long-term care hallway surveillance video to flag rare agitation episodes as anomalies (AUC 0.754).

---

## 3. Care, Rehabilitation, Cognitive Support & Therapeutic Interventions

> **Treatment vs. Support Distinction:** All systems below provide **non-pharmacological support, cognitive engagement, reminiscence, safety monitoring, or caregiver assistance**—they do not act as biological or drug cures for neurodegeneration.

*Entries sorted strictly descending from most recent to oldest.*

* [Supporting Reminiscence Conversations Between Older Adults with Dementia and Caregivers (MemoryLane)](https://arxiv.org/html/2611.19013v1) *(arXiv, Nov 2026)* `[Generative AI]` `[Reminiscence]` `[Care]` — AI peer companion combining AI-generated visual imagery with caregiver moderation controls to facilitate reminiscence conversations in dementia care.
* [Generative AI-Based Active Reminiscence for Middle-Aged and Older Adults Perceiving Cognitive Changes](http://journal.dcs.or.kr/xml/51793/51793.pdf) *(Journal of Digital Contents Society, Nov 2026)* `[Generative AI]` `[Reminiscence]` — UX/UI design of a generative AI-driven active reminiscence system supporting cognitive engagement for older adults experiencing subjective cognitive changes.
* [Immersive Technologies for Cognitive Rehabilitation in Dementia](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999361/) *(PMC, 2026)* `[AR/VR]` `[Rehabilitation]` — Reviews VR, AR, and CAVE interventions showing engagement and short-term gains in global cognition, executive function, episodic memory, and mood during training.
* [Smart Glasses for Older Adults With Cognitive Impairment](https://pmc.ncbi.nlm.nih.gov/articles/PMC12633631/) *(PMC, 2025)* `[Smart Glasses]` `[Assistive Vision]` — Reviews wearable smart glasses (e.g., HoloLens, camera-mounted frames) providing visual/audio prompts, misplaced object detection, hazard alerts, and navigation cues for ADLs.
* [Socially Assistive Robots in Mental Healthcare: Principles and Conceptual Framework for User-Centered Design](https://www.researchgate.net/publication/395647905_Socially_Assistive_Robots_in_Mental_Healthcare_Principles_and_Conceptual_Framework_for_User-Centered_Design) *(Int. J. Social Robotics, Sep 2025)* `[SAR]` `[Affective Vision]` — Outlines user-centered design principles for humanoid/zoomorphic socially assistive robots using multimodal facial, audio, and text emotion recognition in dementia care.
* [Exploring Virtual Reality-Based Reminiscence Therapy on Cognitive Function and Well-Being](https://pmc.ncbi.nlm.nih.gov/articles/PMC12109972/) *(PMC, 2025)* `[AR/VR]` `[Reminiscence]` — Synthesizes VRRT studies demonstrating reductions in apathy and depressive symptoms and increased conversational engagement (while noting limited long-term cognitive durability after cessation).

---

## 4. Prevention, Risk Forecasting & Cognitive Reserve

*Entries sorted strictly descending from most recent to oldest.*

* [A Modular Multiagent AI Explanation Framework and Causal Risk Analysis for Alzheimer's Disease](https://arxiv.org/html/2612.27684v1) *(arXiv, Nov 2026)* `[Explainable AI]` `[Risk]` — Modular multi-agent explanation and causal framework analyzing modifiable risk factors alongside multimodal AD predictions to aid prevention-oriented decision support.
* [Technological Advances in Detecting and Managing Cognitive Impairment](https://arxiv.org/html/2607.28687v1) *(arXiv, Jul 2026)* `[Multimodal]` `[Prevention]` — Integrates AI/ML, imaging, self-supervised EEG foundation models (LaBraM, CBraMod), and the Lancet Commission's 14 modifiable risk factors to inform early prevention strategies.
* [A deep learning algorithm based on fundus photographs to measure retinal vascular parameters and their additional value beyond the CAIDE risk score for predicting 14-year dementia risk](https://www.medrxiv.org/content/10.1101/2025.08.26.25334432v2) *(medRxiv v2, May 2026)* `[Retinal]` `[Risk Forecasting]` — Extracts retinal vascular parameters from a single UK Biobank fundus photograph to improve 14-year incident dementia risk prediction beyond the CAIDE score.
* [REVEAL: Multimodal Vision–Language Alignment of Retinal Morphometry and Clinical Risks for Incident AD and Dementia Prediction](https://arxiv.org/html/2604.18757v1) *(arXiv / MIDL 2026 submission, Apr 2026)* `[Retinal]` `[VLM]` `[Risk Forecasting]` — Contrastively aligns AutoMorph fundus morphometry with narrative lifestyle/clinical risk profiles to forecast incident AD (\~8.68 yrs) and dementia (\~8.49 yrs) before clinical onset.
* [Association of retinal optical coherence tomography metrics and polygenic risk scores with cognitive function and future cognitive decline](https://pmc.ncbi.nlm.nih.gov/articles/PMC12131285/) *(British Journal of Ophthalmology / PMC, 2025)* `[Retinal]` `[OCT]` `[Genetics]` — Combines retinal OCT layer thicknesses with AD/PD polygenic risk scores (PRS) to enhance stratification of future cognitive decline.

---

## 5. VLMs, Better VQAs & Brain-Inspired / AI Cognition for Dementia

*Entries sorted strictly descending from most recent to oldest.*

* [STEM: Active Abductive Reasoning for Long-Horizon Sparse State Tracking](https://arxiv.org/html/2612.03803v1) *(arXiv, Dec 2026)* `[Brain-Inspired]` `[Memory]` — Investigates long-horizon sparse state tracking and dynamic memory updating/forgetting mechanisms relevant to modeling longitudinal cognitive states such as ADNI.
* [From Knowledge Gaps to Scientific Discovery in Alzheimer's Disease (DeepQuest)](https://arxiv.org/html/2611.26343v3) *(arXiv v3, Dec 2026)* `[AI Cognition]` `[Agents]` — Agentic discovery framework that mines and audits knowledge gaps across 4,604 Alzheimer's articles (2024–2026) to generate and verify grounded research hypotheses.
* [MEMOIR-VLM—a multimodal vision-language model for Alzheimer's disease classification and question answering](https://www.frontiersin.org/journals/computational-neuroscience/articles/10.3389/fncom.2026.1902258/full) *(Frontiers in Computational Neuroscience, Sep 2026)* `[VLM]` `[VQA]` `[Neuroimaging]` — Two-stage contrastive CLIP-style 3D T1/DTI/clinical alignment plus FAISS + Mistral-7B RAG pipeline handling missing modalities for case-based AD reasoning, captioning, and open-ended VQA.
* [DementiaCare-Bench & DemCare-VLM: A Modality-Validated Video Benchmark for Dementia Care](https://arxiv.org/html/2609.12929v1) *(arXiv, Sep 2026)* `[VLM]` `[VQA]` `[Video/BPSD]` — Introduces inside-the-loop modality validation (LLM-answerable vs. semantic vs. temporal) and trains DemCare-VLM with contrastive negative clips to move video dependence from −3.3 to +4.5 points.
* [NeuroQA: A Large-Scale Image-Grounded Benchmark for 3D Brain MRI VQA](https://arxiv.org/html/2605.20525v1) *(arXiv, May 2026)* `[VQA]` `[Benchmark]` `[Neuroimaging]` — Assembles 56,953 QA pairs over 12,977 subjects across 12 datasets (including ADNI and AIBL), preventing text-only shortcuts via per-template answer balancing and explicit text-only baselines.
* [OmniBrainBench: A Comprehensive Multimodal Benchmark for Brain Imaging Analysis](https://arxiv.org/html/2511.00846v1) *(arXiv, Nov 2025)* `[VQA]` `[MLLM]` `[Benchmark]` — 9,527 VQA pairs spanning 15 specialized tasks across 5 clinical workflow phases (anatomy, lesion localization, diagnosis/reasoning, prognosis, and treatment decision loop).
* [Bridging Brains and Machines: A Unified Frontier in Neuroscience, Neuromorphic Computing, and AI](https://arxiv.org/html/2507.10722v2) *(arXiv v2, Jul 2025)* `[Brain-Inspired]` `[SNN]` — Surveys connectomics, whole-brain simulations, neuromorphic memory co-location, and brain-inspired agent architectures addressing memory, causal reasoning, and adaptability gaps in AI.
* [Modeling Alzheimer's Disease: From Memory Loss to Plaque & Tangles Formation](https://arxiv.org/html/2410.07503) *(arXiv, Oct 2024)* `[Brain-Inspired]` `[Associative Memory]` — Computational framework coupling associative memory degradation under synaptic loss/noise with metabolic dysfunction driving amyloid plaque and tau tangle progression.

---

## Key Vision-Based Dementia Datasets & Benchmarks

| Dataset / Benchmark | Modalities & Scale | Primary Use | Link |
| :--- | :--- | :--- | :--- |
| **ADNI** | Longitudinal structural MRI, PET, DTI, clinical/cognitive | AD/MCI detection, staging, multimodal progression | [adni.loni.usc.edu](https://adni.loni.usc.edu/) |
| **OASIS (1–4)** | Cross-sectional & longitudinal MRI, PET, clinical cohorts | Aging, memory disorders, dementia neuroimaging | [sites.wustl.edu/oasisbrains](https://sites.wustl.edu/oasisbrains/) |
| **UK Biobank** | Large-scale population cohort (retinal CFP/OCT, brain MRI, genetics) | Incident dementia risk forecasting, retinal/brain biomarkers | [ukbiobank.ac.uk](https://www.ukbiobank.ac.uk/) |
| **NACC** | Multi-center NIA ADRC clinical, neuropathology, and imaging data | Heterogeneous dementia etiologies, longitudinal tracking | [naccdata.org](https://www.naccdata.org/) |
| **NeuroDataHub** | Index of 50+ neuroimaging datasets (incl. AIBL, ADNI, NACC) | Cross-cohort dataset discovery | [blackpearl006.github.io/NeuroDataHub](https://blackpearl006.github.io/NeuroDataHub/) |
| **NeuroQA** | 56,953 QA pairs over 12,977 subjects (12 datasets incl. ADNI/AIBL) | Shortcut-resistant 3D brain MRI VQA evaluation | [arXiv:2605.20525](https://arxiv.org/html/2605.20525v1) |
| **OmniBrainBench** | 9,527 VQA pairs across 15 tasks & 5 clinical phases | Comprehensive multimodal brain imaging MLLM benchmark | [arXiv:2511.00846](https://arxiv.org/html/2511.00846v1) |
| **DementiaCare-Bench** | 94 video clips, 2,023 modality-validated questions (9 BPSD categories) | Video-language reasoning for dementia caregiving | [arXiv:2609.12929](https://arxiv.org/html/2609.12929v1) |

---

## Surveys & Reviews

* [Technological Advances in Detecting and Managing Cognitive Impairment](https://arxiv.org/html/2607.28687v1) *(arXiv, Jul 2026)* — Synthesizes 2023–2026 milestones across AI/ML, imaging, EEG foundation models, biomarkers, and modifiable dementia prevention factors.
* [Immersive Technologies for Cognitive Rehabilitation in Dementia](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999361/) *(PMC, 2026)* — Reviews VR, AR, and CAVE-based cognitive rehabilitation interventions and study outcomes in dementia and MCI.
* [Human-Centered Ambient and Wearable Sensing for Automated Dementia Care](https://arxiv.org/html/2603.05516v1) *(arXiv, Jan 2026)* — Reviews ambient, camera/depth, and wearable sensing pipelines for passive monitoring and autonomy in dementia care.
* [Eye tracking as a diagnostic tool in Alzheimer's disease, mild cognitive impairment, and dementia](https://pmc.ncbi.nlm.nih.gov/articles/PMC12750316/) *(Alzheimer's & Dementia: DADM, Dec 2025)* — Systematic review highlighting antisaccade and exploratory gaze deficits (ML/DL accuracies 0.72–0.97) and biomarker gaps. \[[Screening Script](https://github.com/gustavoveron/DADM_2025_Review)\]
* [Smart Glasses for Older Adults With Cognitive Impairment](https://pmc.ncbi.nlm.nih.gov/articles/PMC12633631/) *(PMC, 2025)* — Scoping review of wearable smart glasses and egocentric visual/audio prompting systems for ADLs and safety.
* [Exploring Virtual Reality-Based Reminiscence Therapy on Cognitive Function and Well-Being](https://pmc.ncbi.nlm.nih.gov/articles/PMC12109972/) *(PMC, 2025)* — Reviews immersive VR reminiscence therapy designs, apathy/mood outcomes, and usability challenges for PwCI.
* [Alzheimer's Disease Detection from Retinal Images Using Machine Learning and Deep Learning Techniques: A Perspective](https://www.researchgate.net/publication/391344291_Alzheimer's_Disease_Detection_from_Retinal_Images_Using_Machine_Learning_and_Deep_Learning_Techniques_A_Perspective) *(Applied Sciences, Apr 2025)* — Perspective on ML/DL pipelines using fundus, OCT, and OCTA images for non-invasive AD screening.

---

## Open-Source Repositories

* [MLNeurosurg/neurovfm](https://github.com/MLNeurosurg/neurovfm/blob/main/neurovfm/train/README.md) — NeuroVFM training pipeline supporting Vol-JEPA 3D ViT pretraining, MIL diagnostic heads, and multimodal LLM findings fine-tuning (SFT).
* [aramis-lab/clinicadl](https://github.com/aramis-lab/clinicadl) — Open-source Python library (PyTorch, MONAI, TorchIO) for reproducible, leakage-free deep learning in BIDS-standard neuroimaging.
* [openmedlab/RETFound_MAE](https://github.com/openmedlab/RETFound_MAE) — Official implementation and pretrained ViT-Large CFP/OCT weights for RETFound (*Nature* 2023).
* [saeed5959/ad](https://github.com/saeed5959/ad) — Six-stream MRI-PET fusion network with control-anchored causal validation and ROI ablation experiments on ADNI.
* [lisqzqng/Video-based-gait-analysis-for-dementia](https://github.com/lisqzqng/Video-based-gait-analysis-for-dementia) — Code, demo videos, and 3D skeleton gait dataset for video-based AD and DLB assessment.
* [compneurobilbao/begibraintool](https://github.com/compneurobilbao/begibraintool) — BegiBrainTool standardized PsychoPy eye-tracking and biometric screening toolkit for Alzheimer's and Parkinson's research.
* [gustavoveron/DADM_2025_Review](https://github.com/gustavoveron/DADM_2025_Review) — Automated screening script for the *Alzheimer's & Dementia: DADM* (2025) eye-tracking systematic review.
* [billzyx/awesome-dementia-detection](https://github.com/billzyx/awesome-dementia-detection) — Community-curated Awesome List covering broader multimodal dementia detection research.
