
## **Machine Learning - Deep Learning Projects**

### Advanced Projects in DSP & ML/DL

This repository showcases cutting-edge R&D projects in **Digital Signal Processing (DSP)** and **Machine/Deep Learning (ML/DL)**, focusing on **noise reduction** and **custom signal transforms** (e.g., modified CWT/STFT) for detecting anomalies in acoustic and vibration signals. Drawing on expertise in optimization, calculus, and linear algebra, these developments enable real-time feature extraction for applications like environmental sound analysis and classification. They also support industrial sound monitoring, with potential extensions to rotating machinery failure detection (bearings, motors, rotors), HVAC fault detection and diagnosis (pumps, compressors, valves), and drilling telemetry monitoring.

- #### <ul>[Bearing Fault Early Detection with Custom DSP Features](https://github.com/DrStef/Bearing-Fault-Early-Detection-with-Custom-DSP-Features_v01/blob/main/README.md)</ul>

<ul><ul>

A collection of high-performance pipelines for **early fault detection** in rotating equipment, validated on the NASA Prognostics Dataset (20 kHz, 984 frames, Bearing 1 failure ~frame 530–540).

#### Phase III – Cross-Covariance STFT (cC-STFT) + CNN Autoencoder

Upstream Wiener denoising + multi-band sub-band cross-covariance STFT (cC-STFT, 256×256×2: log-magnitude + unwrapped phase) assembled from four spectral blocks (cov12, cov13, cov14, cov23).  
Trained on ~250 healthy super-frames only (no data augmentation).  
Unilateral CUSUM on reconstruction MSE flags early degradation at super-frame **345**, followed by a sustained 30-frame precursor streak (**351–380**) and later escalation from **536+**.  
The methodology is fully open and reproducible in the notebook.

<div align="center">
 
|<p align="center"><img src="https://github.com/DrStef/Bearing-Fault-Early-Detection-with-Custom-DSP-Features_v01/blob/main/pictures/Scaled_cC_STFT_example.png" align="right" width="400px"/></p> |   <p align="center"><img src="https://github.com/DrStef/Bearing-Fault-Early-Detection-with-Custom-DSP-Features_v01/blob/main/pictures/MSE_loss_graphs.png "   align="right"  width="300px"/></p> |     <p align="center"><img src="https://github.com/DrStef/Bearing-Fault-Early-Detection-with-Custom-DSP-Features_v01/blob/main/pictures/CUSUM_MSE_v54.png"  align="right"  width="400px"/></p> |
|:------:|:------:|:------:|
| <p align="center"> <sub> <i> Two-channel $256 \times 256$ \texttt{cC-STFT} <br> (log-mag \& unwrapped phase) </i> </sub> </p>|  <p align="center"> <sub> <i> Reconstruction MSE across super-frames (healthy baseline band shown)</i> </sub> </p>| <p align="center"> <sub> <i> Unilateral CUSUM alert at 345, 30-frame streak 351--380, escalation at 536+ </i> </sub> </p>|

</div>







#### Phase II - Early Fault Detection with Custom btstft Transform

Classical time-domain indicators (RMS, kurtosis, crest factor) only react around frames **520–540**.  
Our methods detect the **very first fault signatures** as early as **frames 450–470** — a consistent pre-alarm **60–90 frames** (~1–1.5 minutes) ahead, with robust and repeatable results.

**Part I** – Initial Research  
Time-series analysis, spectral insights (FFT), Wiener denoising, LSTM on STD/kurtosis sequences.

**Part II** – CNN Autoencoder with bTSTFT  
Precomputed custom bTSTFT transforms (magnitude + phase) on Wiener-denoised surframes (5-frame sliding window) + CNN autoencoder. Reconstruction error (MSE) + CUSUM deliver consistent early detection below frame 450, significantly outperforming traditional metrics.

Note: The pipeline requires significant compute resources (no real-time edge deployment; runs comfortably on modern laptops/servers with GPU acceleration).

All code and precomputed data (.npy tensors) are open-source and reproducible. For details on the custom bTSTFT method, contact me.

#### Applications
- Rotating machinery (bearings, gearboxes, motors, pumps, rotors)  
- Oil & Gas drilling telemetry (mud motors, top-drive, drill-string vibration)  
- Wind-turbine drivetrains  
- Any system where catching a fault days instead of minutes ahead saves millions
<br>

<div align="center">
 
|<p align="center"><img src="https://github.com/DrStef/Bearing-Fault-Early-Detection-with-Custom-DSP-Features_v01/blob/main/pictures/FFT_Frame540_Bearing1_Wiener.png" align="right" width="400px"/></p> |   <p align="center"><img src="https://github.com/DrStef/Bearing-Fault-Early-Detection-with-Custom-DSP-Features_v01/blob/main/pictures/btstft_510.png "   align="right"  width="300px"/></p> |     <p align="center"><img src="https://github.com/DrStef/Bearing-Fault-Early-Detection-with-Custom-DSP-Features_v01/blob/main/pictures/cusum_test_mse.png"  align="right"  width="400px"/></p> |
|:------:|:------:|:------:|
| <p align="center"> <sub> <i> Magnitude FFT - Frame 540 early degradation <br> Raw v. Wiener denoised </i> </sub> </p>|  <p align="center"> <sub> <i> btstft transform Mag + Phase - Frame 510</i> </sub> </p>| <p align="center"> <sub> <i> Cusum on Test mse  (triggers alarm at frame 448)  </i> </sub> </p>|

</div>

</ul></ul>

<br>

- #### <ul>[MIMII Datasets: Unsupervised Classification of Valve Sounds - Valve Fault Detection](https://github.com/DrStef/MIMII/blob/main/README.md)</ul>

<ul><ul>
 
This project develops an automatic unsupervised classification model to diagnose valve faults in industrial machinery using acoustic signals from an 8-microphone circular array, leveraging the MIMII dataset (CC BY-SA 4.0, Hitachi, Ltd., https://zenodo.org/records/3384388). <br> 
 We introduced a novel ACSTFT transform, achieving an impressive ROC AUC of 0.99 on the +6dB valve dataset, and trained a CNN-Autoencoder for robust anomaly detection. <br>
Unlike standard MIMII challenge approaches that classify noisy signals directly, we prioritize denoising using MVDR beamforming combined with a custom Generalized Sidelobe Canceler (GSC), transforming the array into a noise-robust “sensor.”<br>
Focused exclusively on valves, this model enhances fault detection in challenging industrial environments, offering a practical solution for machinery monitoring. Explore the code, ROC curves, and spectrograms showcasing our results.
<br><br>
 
<b> Applications </b>  <br>
- <b> Rotating machinery </b> Failure Detection: bearings, motors,rotors.  <br>
- <b> HVAC </b> Fault detection and diagnosis (FDD): pumps, compressors, valves.

<br>

 |<p align="center">   <img src="https://github.com/DrStef/MIMII-Unsupervised-classification-of-valve-sounds/blob/main/results/plot/acstft_magnitude_spectrograms_1p5s_July03_v08.png"  width="165"  />  </p>    |  <p align="center"> <img src="https://github.com/DrStef/MIMII-Unsupervised-classification-of-valve-sounds/blob/main/results/plot/id04_ModelACSTFT_seed42_RocAuc_v01.png" width="150"  /> </p> | <p align="center"> <img src= "https://github.com/DrStef/MIMII-Unsupervised-classification-of-valve-sounds/blob/main/results/plot/id04_ModelACSTFT_seed42_MSE_v01.png"  width="175" /></p>|  <p align="center"> <img src= "https://github.com/DrStef/MIMII-Unsupervised-classification-of-valve-sounds/blob/main/results/plot/8micsArray_mvdr_1000Hz.png"  width="150" /></p>               |  <p align="center"> <img src= "https://github.com/DrStef/MIMII-Unsupervised-classification-of-valve-sounds/blob/main/results/plot/NR_10sClip_mvdr_em_vad_2s.png"  width="125" /></p>         |
|:------:|:------:|:------:|:------:|:------:|       
 |<p align="center"> <sub> <i> Novel ACSTFT Transform <br> Top: 3x normal, bottom: 3x default </i> </sub>  </p>  |  <p align="center"> <sub><i> ROC-AUC= 0.99 <br> Valve Type id_04  </i>  </sub>  </p>       |   <p align="center"> <sub><i> Reconstruction error (MSE) <br> Valve type id_04  </i></sub>  </p> |  <p align="center"> <sub><i> MVDR beamforming <br> Beampattern 1000Hz  </i> </sub>  </p> |    <p align="center"> <sub><i> Denoised Valve Sound Signals <br> with VAD Decision  </i></sub>  </p> |    

 </ul></ul>
 <br>

 
 - #### <ul>[KEMAR + VR Headset — Acoustic Beamforming with Mesh2HRTF](https://github.com/DrStef/Acoustic_Beamforming_with_mesh2HRTF/blob/main/README.md)</ul>
<ul><ul>
An open-source numerical workflow for acoustic array design and spatial filtering on complex wearable geometries, combining boundary element methods (**Mesh2HRTF / NumCalc**) with a 4-microphone Minimum Variance Distortionless Response (**MVDR**) beamformer.



<div align="center">

| <img src="https://github.com/DrStef/KEMAR-VR_Headset_Acoustic_Beamforming_with_Mesh2HRTF/blob/main/pictures/Mesh_BEM_Kemar_VRHeadset.png" width="300px"/> |
|:---:|
| *KEMAR + VR Headset — Boundary Element Model*<br>*Microphone array 1234 on the right side.* |

</div>





##### What we actually achieve

* **Open BEM Validation:** Rigorous benchmarking of Burton–Miller collocation BEM against analytical plane-wave solutions (Morse & Ingard) on a $0.1\,\mathrm{m}$ rigid sphere, mapping discretization tolerances, quadrature errors ($\sim 0.3\,\mathrm{dB}$ low-frequency tilt), and optimal point-source standoffs ($2\,\mathrm{mm}$).
* **Wearable Array Simulation:** Integration of a KEMAR-style dummy with a generic VR headset to evaluate a 4-microphone end-fire array ($2.5\,\mathrm{cm}$ spacing) in the critical $100\,\mathrm{Hz}$–$8\,\mathrm{kHz}$ AR/VR audio band.
* **Robust Spatial Filtering:** Custom MVDR weights with adaptive white-noise gain (WNG) flooring ($-25\,\mathrm{dB}$ below $500\,\mathrm{Hz}$, ramping to $-30\,\mathrm{dB}$ above $1\,\mathrm{kHz}$) to suppress solver noise and stabilize directivity index (DI) performance.

##### Repository Structure

* **Part I – BEM Solver Validation:** Sphere mesh analysis (5120 elements, Ico-5), ML-FMM cluster sizing, and point-source vs. piston trade-offs.
* **Part II – KEMAR + VR Headset Beamforming:** Far-field transfer functions ($\mathbf{r}_{\mathrm{look}} = (1,0,0)\,\mathrm{m}$), 3D directivity balloons, and planar spatial aliasing analysis ($f_c \approx 6.86\,\mathrm{kHz}$ governed by $\lambda/2$ criteria).

*Note: The optimizer implementation is proprietary and omitted; meshes, computed TFs, and example evaluation patterns are fully open-source and reproducible.*

##### Applications

* **AR / VR Audio:** Spatial audio capture, voice pick-up, and adaptive noise cancellation on head-mounted displays.
* **Smart Hearables & Headsets:** Multi-microphone array design, diffraction and scattering compensation around human anatomy.
* **Acoustic Sensor Arrays:** Superdirective beamforming, sound-source localization (SSL), and binaural processing pipelines.

<br>
<div align="center">

|<p align="center"><img src="https://github.com/DrStef/Acoustic_Beamforming_with_mesh2HRTF/blob/main/pictures/array51_kemar_VR_headset_pboundary_mics4.png" align="right" width="250px"/></p> |<p align="center"><img src="https://github.com/DrStef/Acoustic_Beamforming_with_mesh2HRTF/blob/main/pictures/array51_kemar_VR_headset_Beam3D_1kHz.png" align="right"  width="250px"/></p> |<p align="center"><img src="https://github.com/DrStef/Acoustic_Beamforming_with_mesh2HRTF/blob/main/pictures/array51_kemar_VR_headset_PlanarDirectivity.png"  align="right"  width="220px"/></p>|
|:------:|:------:|:------:|
|<p align="center"> <sub> <i> Boundary pressure (reciprocity) <br> Microphone 4 at 4 kHz </i> </sub> </p>| <p align="center"> <sub> <i> MVDR Beamforming  <br> 3D Beampattern - 1 kHz </i> </sub> </p>|<p align="center"> <sub> <i> Directivity v. Frequency <br> Horizontal Plane z=0  </i> </sub> </p>|

</ul></ul>
</div>

 </ul></ul>
 <br>

 - #### <ul>[Open Multi-Microphone Auralization for Wearable Beamforming (KEMAR + VR Headset)](https://github.com/DrStef/3DAuralization_Kemar_VRHeadset_mics1234_v001)</ul>
<ul><ul>

This repository provides realistic 4-channel speech + ambient noise mixtures for research on wearable microphone arrays (VR/AR headsets, smart glasses).

Mixtures are generated by projecting clean LibriSpeech clips and free binaural ambient recordings (streets, restaurants, traffic…) onto a 4-microphone end-fire array mounted on a KEMAR-style head + generic VR headset, using high-fidelity **Mesh2HRTF** BEM transfer functions from the companion repository.

<div align="center">

| <img src="https://github.com/DrStef/3DAuralization_Kemar_VRHeadset_mics1234_v001/blob/main/pictures/BEM_model_mics1234_right.png" width="200px"/> | <img src="https://github.com/DrStef/3DAuralization_Kemar_VRHeadset_mics1234_v001/blob/main/pictures/Target_scenario_v01.png" width="500px"/> |
|:---:|:---:|
| *KEMAR + VR Headset — Boundary Element Model*<br>*Microphone array 1234 on the right side.* | *Target scenario: VR headset capturing speech in a noisy restaurant* |

</div>

#### What we actually achieve

- Physics-informed multi-microphone data generation without cloud dependency or proprietary engines.
- Support for classical spatial filtering (MVDR, LCMV) and pseudo-GSC architectures with orthogonal speech and noise channels.
- Ready-to-use datasets for training physics-informed neural enhancement models (U-Net on clean / MVDR / noise channels, etc.).
- Open, reproducible pipeline: users can select any subset of the 4 microphones to match their hardware.

**Companion repository (mesh + BEM transfer functions):**  
[KEMAR-VR_Headset_Acoustic_Beamforming_with_Mesh2HRTF](https://github.com/DrStef/KEMAR-VR_Headset_Acoustic_Beamforming_with_Mesh2HRTF)

**Applications:** VR/AR headsets, smart glasses, and other wearable multi-microphone systems for speech enhancement and noise reduction in real environments.

</ul></ul>
<br>

- #### <ul>[Advanced Speech Denoising: Complex Masks in STFT (with future CWT extension)](https://github.com/DrStef/stft-cwt-complex-mask-denoising)</ul>

<ul><ul>

**High-Fidelity Signal & Speech Denoising: From STFT Subbanding to Continuous Wavelet Transforms**

> **Industrial Origin & Validation Paradigm:** This project was fundamentally engineered for industrial acoustic monitoring, predictive maintenance, and real-time machine diagnostics (e.g., structural mechanical impacts, bearing fault detection, and harsh factory environments). To rigorously validate the network's phase tracking and edge-case preservation under extreme stress, the architecture has been benchmarked on highly non-stationary speech-in-noise mixtures.

---

##### Repository Focus & Core Architecture

This repository hosts a production-grade, lightweight convolutional neural network (**SimpleUNet_v12**) tailored for high-fidelity signal enhancement in hostile acoustic environments. 

##### Phase-Aware Complex Masking (v12 Engine)
The core architecture departs from standard magnitude-only spectral masking by enforcing a native, synchronized **Cartesian Complex Ideal Ratio Mask (cIRM)** pipeline. This approach fully preserves sub-millisecond phase tracking, successfully eliminating legacy raw-magnitude distortions, hoarseness, and musical noise artifacts.

##### Advanced Subbanding & Psychoacoustic Constraints (v12p / v12q)
* **The "Dog Bone" / Banana Clamping Profile:** Inspired by the *Speech Banana* bounds in audiology, the network registers a frequency-dependent, anisotropic constraint vector ($K_{\text{dog-bone}}$). 
* **Frequency Split Boundary ($f_b$):** Implements a dedicated multi-band subbanding framework. It applies strict, tight constraints at extreme low frequencies to block crushing sub-bass interference (e.g., helicopter rotor wash) while expanding the vector space at high frequencies (above 3500 Hz) to let the U-Net surgically isolate noise without stripping unvoiced fricatives.
* **Empirical Validation:** Fully trained and validated on complex **LibriSpeech** clean speech sequences blended with non-stationary environmental and industrial noise profiles from the **ESC-10/50** datasets (including rain, wind, heavy engines, and rotor wash), delivering exceptional performance on both male and female voices.

---

##### Future Direction: Continuous Wavelet Transform (CWT)

While the current STFT-subband pipeline offers surgical precision for stationary and rolling environmental noise, the roadmap targets the integration of a **Continuous Wavelet Transform (CWT)** multi-resolution pipeline. 
* **Objective:** Achieve superior, optimal time-frequency localization specifically tailored for highly impulsive, transient industrial noises and non-stationary mechanical shocks (e.g., transient structural cracks, bearing spalls, and erratic industrial impacts) where legacy fixed-window Fourier analysis encounters its physical limits.

---

##### Project Objectives

* **Industrial Monitoring & Diagnostics:** Develop lightweight, deployment-ready denoising models suitable for real-world automated edge-monitoring and predictive maintenance.
* **High-Fidelity Communications:** Optimize phase-intelligent pipelines for crystal-clear voice communications in extreme environments and advanced hearing assistance hardware.
* **Open Science & Auditing:** Provide fully interactive Jupyter Notebooks allowing users to generate custom mixtures, inspect native log-linear magnitude error maps, and directly audit performance via localized audio demos.
<br>

<div align="center">

|<p align="center"><img src="https://github.com/DrStef/stft-cwt-complex-mask-denoising/blob/main/results/v12p_Female_voice_Helico_S32_N81_10s_SNR6dB_STFT_Native_4panel.png" align="center" width="800px"/></p> | 
|:------:|
| <p align="center"> <sub> <i> 2 seconds frame: magnitude of STFT - female voice + Helicopter SNR= 6 dB </i> </sub> </p>| 

</div>

 </ul></ul>
 <br>
 
- #### <ul>[Deep Learning and Digital Signal Processing for Environmental Sound Classification (supervised)](https://github.com/DrStef/Deep-Learning-and-Digital-Signal-Processing-for-Environmental-Sound-Classification/blob/main/README.md) </ul>
<ul><ul>

Automatic Environmental Sound Classification (ESC) leverages the ESC-50 dataset (and its ESC-10 subset) developed by Karol Piczak, as detailed in his paper titled: 
<b><i> "ESC: Dataset for Environmental Sound Classification." </i></b> by Karol J. Piczak. 2015. In Proceedings of the 23rd ACM international conference on Multimedia (MM '15). Association for Computing Machinery, New York, NY, USA, 1015–1018. https://doi.org/10.1145/2733373.2806390" 
<br clear="left"/> <br>
This dataset serves as a foundation for research in audio event recognition. 

Advancements in ESC Using Multi-Feature CNNs:

We propose a two-stages classification approach with Multi-feature Convolutional Neural Networks (CNNs), achieving near-perfect accuracy rates, specifically reaching up to 99%. This high accuracy is attributed to innovative pre-processing techniques that combine mel-spectrograms with complex wavelet transforms (CWT).

Resolution of Remaining Classification Challenges:

A notable challenge in ESC-10 sound classification was the confusion between "sea waves" and "rain" sounds. This issue was addressed by developing an original transformation of the complex CWT, termed <i>aT-CWT</i>. This transformation replaces the phase component of the CWT for stationary and pseudo-stationary sounds with a Gaussian distribution, enhancing the model's ability to differentiate between similar sounding environmental events. <br>
By integrating the <i>aT-CWT</i> transformation, the multi-feature CNN model has now achieved 100% accuracy in classifying environmental sounds from the ESC-10 dataset. 
<br>
|<p align="center"><img src="https://github.com/DrStef/Deep-Learning-and-Digital-Signal-Processing-for-Environmental-Sound-Classification/blob/main/esc10_sound_classification/docs/figures/at_CWT_seawave116.png" align="right" width="200px"/></p> | <p align="center"><img src="https://github.com/DrStef/Deep-Learning-and-Digital-Signal-Processing-for-Environmental-Sound-Classification/blob/main/esc10_sound_classification/docs/figures/at_CWT_rain48.png"   align="right"  width="200px"/></p> | <p align="center"><img src="https://github.com/DrStef/Deep-Learning-and-Digital-Signal-Processing-for-Environmental-Sound-Classification/blob/main/esc10_sound_classification/docs/figures/esc10_v23_100pc.png"  align="right"  width="300px"/></p> |
|:------:|:------:|:------:|
| <p align="center"> <sub> <i> aT-CWT transform: "seawave" </i> </sub> </p>|  <p align="center"> <sub> <i> aT-CWT transform: "rain" </i> </sub> </p>| <p align="center"> <sub> <i> Confusion Matrix with aT-CWT </i> </sub> </p>|

</ul></ul>


- #### <ul>[Machine Learning and Digital Signal Processing for Genome Classification (supervised)](https://github.com/DrStef/Machine-Learning-and-Digital-Signal-Processing-for-Genome-Classification/blob/main/README.md) </ul>
<ul><ul>

<img src="https://github.com/DrStef/Machine-Learning-and-Digital-Signal-Processing-for-Genome-Classification/blob/main/LOG_REG_Fungi_ConfusionMatrix.png"  align="right"  width="200px"/>
<br>
<img src="https://github.com/DrStef/Machine-Learning-and-Digital-Signal-Processing-for-Genome-Classification/blob/main/SVM_Bird_Fish_Mammal_Classification.png"  align="right"  width="300px"/>

In this project, we are developing effective methods for classifying mitochondrial genomes (DNA sequences) using Digital Signal Processing (DSP), Machine Learning (ML), and Deep Learning (DL). This research is ongoing, and we plan to publish our results regularly. As a starting point, we analyzed the paper titled: <br>
 <i><b> "ML-DSP: Machine Learning with Digital Signal Processing for ultrafast, accurate, and scalable genome classification at all taxonomic levels" </b></i> by Gurjit S. Randhawa , Kathleen A. Hill and Lila Kari. https://doi.org/10.1186/s12864-019-5571-y
<br><br>
The alignment-free DNA sequence classification approach: <i>ML-DSP</i>, proposed by Gurjit S. Randhawa has proven to be very effective. <br>  By introducing a simple alignment technique alongside short Fast Fourier Transforms (FFTs), termed <i>ML-FFT + SoftAlign</i>, we have surpassed the performance of <i>ML-DSP</i>, particularly with challenging datasets such as those from Fungi and Insects.

 </ul></ul>
 <br>



 

 - #### <ul>[DeltaNotes: A Curated Collection of Advanced Reasoning Challenges for Testing LLMs Math Reasoning](https://github.com/DrStef/DeltaNotes)</ul>
<ul><ul>
This repository is a handpicked anthology of intricate mathematical and logical problems designed to probe the limits of AI reasoning capabilities. From differential equations and series convergence to probabilistic asymptotics and spectral inversions, each challenge demands multi-step deduction, symbolic manipulation, and creative insight—perfect for benchmarking LLMs like Grok or GPT. <br>
Whether you're an AI researcher honing models or a math enthusiast seeking tough puzzles, DeltaNotes will offer 50+ problems with hints, solutions, and code snippets for verification. Under construction, problems are added on a weekly basis. <br>
Explore, test, and contribute: Turn theory into AI stress-tests! 
 </ul></ul>
 <br>
 
 
- #### <ul>Deep Learning and Digital Signal Processing: Voice Activity Detection (VAD)</ul>

- #### <ul>Machine Learning and Digital Signal Processing: Sound Source Localization (SSL)</ul>



<br>
<br>

### **Standard projects**
  
This section is a portfolio of Machine Learning projects with Python and various visualization and analysis tools. Most of these projects were carried out within the framework of IBM certifications. They are presented with Jupyter Notebooks. <br>
Some projects have been improved by incorporating more in-depth data analysis, better graphs, advanced ML techniques. 

- #### <ul> [SpaceX Falcon 9 First Stage Landing Prediction](https://github.com/DrStef/Applied_Data_Science_Capstone_SpaceX_IBM/blob/main/README.md) </ul>      
<ul><ul> <img src="https://github.com/DrStef/Applied_Data_Science_Capstone_SpaceX_IBM/blob/main/spacex-MEW1f-yu2KI-unsplash.jpg"  align="right"  width="200px"/>
In this project, we predict if the Falcon 9 first stage will land successfully. Project includes: SpaceX data collection, Data Wrangling, Webscraping,  EDA with SQL Queries & Data visualization, SpaceX Launch Records Dashboard, Launch Sites Locations Analysis with Folium, Machine Learning classification with optimization of hyperparameters and selection of best model: KNN, Decision Tree, SVM, Logistic Regression. </ul></ul>

 
- #### <ul> [**Machine Learning with Python - (IBM Data Science Certificate)**](https://github.com/DrStef/Machine_Learning_with_Python-IBM/blob/main/README.md)

 <ul><ul><img src="https://github.com/DrStef/Machine_Learning_with_Python-IBM/blob/main/density_based_clustering_weather_001.png"  align="right"  width="200px"/>
A widerange of small projects with various ML techniques, prediction, supervised and unsupervised classification: Linear Regression, Polynomial Regression, Non-Linear Regression, Recommandation Systems, KNN, Customer Segmentation with K-Means, Hierarchical Clustering, Density-Based Clustering, Logistic Regression. </ul></ul>

 
- #### <ul> [House sales in King County USA (IBM Course - Data Analysis with Python)](https://github.com/DrStef/House_Sales_in_King_County_USA_IBM/blob/main/README.md) </ul>   
 
<ul><ul>
<img src="https://github.com/DrStef/House_Sales_in_King_County_USA_IBM/blob/main/Project_House_Sales_in_King_County_USA_v003_LTX/output_60_0.png"  align="right"  width="200px"/> 
The project consists of finding the best model for predicting home prices in King County, USA in Washington State, based on a dataset of homes sold between May 2014 and May 2015. Prediction accuracy was improved by implementing a spline regression model.<br>  One Jupyter Notebook includes interactive Folium maps (interactive maps will not display on Github). </ul></ul>
<br> 
 
- #### <ul> [Loan status prediction using Classification Algorithms - (IBM Data Science certificate)](https://github.com/DrStef/Loan-Status-Prediction-using-Classification-Algorithms_IBM/blob/main/README.md)</ul> 
  
<ul><ul><img src="https://github.com/DrStef/Loan-Status-Prediction-using-Classification-Algorithms_IBM/blob/main/Loan_gender.png"  align="right"  width="200px"/> 
Loan Status Prediction using Supervised Classification Algorithms: KNN, Decision Tree, SVM, Logistic Regression.</ul> </ul> 

<br>

## **Data Analysis**

- #### <ul> [Insights in Boston real estate - Statistical analysis](https://github.com/DrStef/Statistics-for-Data-Science-with-Python/blob/main/README.md)    </ul>
    
<ul><ul><img src="https://github.com/DrStef/Statistics-for-Data-Science-with-Python/blob/main/real_estate_boston_001.png"  align="right"  width="200px"/> 
Old dataset on housing prices derived from the U.S. Census Service to present insights based on our experience in Statistics. Median value of houses bounded by the Charles river, of owner-occupied units built before 1940, relationship between Nitric oxide concentrations and the proportion of non-retail business acres per town, impact of weighted distance to the five Boston employment centres on the median value of owner-occupied homes. </ul> </ul> 
 
- #### <ul> [Data Analysis with Python](https://github.com/DrStef/Data-Analysis-with-Python/blob/main/README.md) </ul>

<ul><ul><img src="https://github.com/DrStef/Data-Analysis-with-Python/blob/main/Data_Analysis_Python_003.png"  align="right"  width="200px"/> 
<br>
Dataset: car dataset including various makes, specifications and prices. <br>
After cleaning the dataset, running statistics, identifying the most relevant variables, we develop several models that will predict the price of a car using a set of features/variables.   </ul> </ul> 
<br clear="left"/> 
 
- #### <ul> [Data Visualization with Python](https://github.com/DrStef/Data-Visualization-with-Python/blob/main/README.md)</ul>

<ul><ul> 
 
 |<p align="center">   <img src="https://github.com/DrStef/Data-Visualization-with-Python/blob/main/Canada_immigration_wordcloud.png"  width="150"  />                        </p>    |  <p align="center"> <img src="https://github.com/DrStef/Data-Visualization-with-Python/blob/main/Crime_SF_folium_v02.png" width="200"  /> </p> | <p align="center"> <img src= "https://github.com/DrStef/Data-Visualization-with-Python/blob/main/Choropleth_can_immigration.png" width="200" /></p>|
| ---       | ---                          |   ---         |
 |<p align="center"> <sub><b> <i> Word Cloud </i> </b> </sub>  </p>  |  <p align="center"> <sub><b><i> Folium with markers </i> </b> </sub>  </p>       |   <p align="center"> <sub><b><i> Choropleth </i></b> </sub>  </p> |

 </ul></ul>
 
- #### <ul> **Databases and SQL for Data Science**</ul> 

- #### <ul> **Stock extraction \& vizualisation - yFinance, Webscraping**</ul> 
  

<br>
<br>
 
## **Digital Signal Processing**

 - #### <ul> **Microphone Array - Beamforming** </ul> 
 - #### <ul> **6 microphones circular array - Generalized Sidelobe Canceller (GSC) - Validation**   </ul>
 - #### <ul> [**Binaural Beamforming - Generalized Sidelobe Canceller (GSC) - Validation**](https://github.com/DrStef/Binaural_Beamforming/blob/main/README.md)</ul>
 - #### <ul> **A few words about complex wavelet transforms**   </ul>
 
<br>

 
## **Modeling and Scientific Computing**
<br>

- #### <ul>**Integral equation - Boundary Elements Method (BEM)**</ul> 
 
- #### <ul> [**Electroacoustics - Simulations**](https://github.com/DrStef/Electroacoustics/blob/main/README.md) </ul> 
 
- #### <ul> [**Discrete optimization: Genetic Algorithms - Bin-packing**](https://github.com/DrStef/Discrete-Optimization/blob/main/README.md)</ul> 
 
- #### <ul> [**Matplotlib - 3D surfaces**](https://github.com/DrStef/Complex-3D-surfaces-with-Matplotlib/blob/main/README.md)</ul> 
 
 <ul><ul> 
 
| <p align="center"> <img src= "https://github.com/DrStef/Complex-3D-surfaces-with-Matplotlib/blob/main/Fig8_torus03.png" width="150" /></p>                            |<p align="center">   <img src="https://github.com/DrStef/Complex-3D-surfaces-with-Matplotlib/blob/main/Gyroid.png"  width="150"  />                        </p>    |  <p align="center"> <img src="https://github.com/DrStef/Complex-3D-surfaces-with-Matplotlib/blob/main/Poly_002.png" width="150"  /> </p> | <p align="center"> <img src= "https://github.com/DrStef/Complex-3D-surfaces-with-Matplotlib/blob/main/Helicoid_Catenoid_v3.gif" width="150" /></p>|
| ---     | ---   | ---   |   ---    |
  |  <p align="center">  <sub><b> <i>  "Figure 8" toroid </i> </b> </sub>     </p>               |<p align="center"> <sub><b> <i>  Gyroid </i>  </b> </sub>  </p>  |  <p align="center">  <sub><b><i> Truncated cuboctahedron </i></b> </sub>   </p>       |   <p align="center">  <sub><b> <i> Helicoid-Catenoid </i></b> </sub>  </p> |

 </ul></ul>
 
<br>
<br>


## **I'm Dr. Stef (@DrStef)**

Crafting DSP & ML/DL innovations that uncover hidden signals in noise, grounded in rigorous numerical analysis and real-world impact.

Audio & Signal Processing scientist blending mathematical precision, custom transform design, and ML-driven anomaly detection to transform chaotic data into actionable insights for industrial and environmental applications.

What drives me most in DSP/ML is the thrill of R&D: Distilling cutting-edge theory (NR gains, STFT, wavelets, synchrosqueezing) into tools that solve tough problems, like detecting valve faults or drilling vibrations before they escalate.

⇒ Signal Analysis Rigor - Advanced time-frequency methods (CWT, STFT, Mel-Spectrograms) for non-stationary phenomena  
⇒ Noise Reduction & Enhancement - Beamforming, VAD, and adaptive filters achieving >20 dB SNR gains in multi-sensor setups  
⇒ Mathematical Foundations - Expertise in calculus, linear algebra, and optimization for feature extraction and model stability  
⇒ ML/DL Innovation - CNN, CNN autoencoders and genetic algorithms for unsupervised anomaly detection in acoustics/vibrations  
⇒ Industrial Applications - 25+ years in electroacoustics, computational mathematics, DSP, in Telecom & Consumer Electronics industries, Intelligent Building and Safety Industry. | PhD in Mech. Engineering: Numerical Analysis (BEM/FEM) and Optimization.

I develop open-source pipelines that bridge numerical rigor with practical engineering, specializing in custom transforms for anomaly detection in noisy environments. From environmental sound classification to industrial valve diagnostics, my work advances real-time ML for telemetry and beyond.

▶ Mission: Empowering engineers with math-backed DSP tools that turn signal chaos into predictive power—building the future of acoustic, vibrations, signals  intelligence, one transform at a time.



<!--  - #### <ul> **Linear Algebra problems**   </ul>  --> 
<br>
<br>
<br>  

  
🔭 I’m currently working on advanced projects in ML & DL <br>
👯 I’m looking to collaborate on Digital Signal Processing, Machine Learning, Deep Learning <br>
📫 How to reach me: <i>stephane.dedieu@bloo-audio.com</i> <br>
 

<!--
**DrStef/DrStef** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on advanced projects in ML & DL. 
- 🌱 I’m currently learning Tensorflow
- 👯 I’m looking to collaborate on Digital Signal Processing, Machine Learning, Deep Learning
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: <i>stephane.dedieu@bloo-audio.com</i>
- ⚡ Hobbies: stock market, economics, geopolitics.
- ⚡ Fun fact: ...

Modeling is the process that formalizes a concrete problem in mathematical terms accessible to analysis and numerical calculation.

Scientific computing is the interdisciplinary field that brings together the methods and algorithms for performing, using computers, numerical simulations based on a scientific approach. Most models involve equations (differential or partial derivatives) too complicated to be solved by elementary methods or using computer algebra techniques. Scientific computing proposes to give approximate numerical solutions to these models. The development of scientific computing is linked to the regular increase in the power of computers. It is therefore a constantly evolving sector.

Companies that use and develop modeling and scientific computing range from large state-owned or private companies responsible for designing and developing complex systems to small companies or start-ups specializing in software development. They operate in all sectors of activity: aeronautics and space, energy and environment, automotive, services and telecommunications, civil engineering. Reserved for the upstream dimensioning and verification of complex systems until recently, digital simulation has become widespread because it saves significant time on the design and production cycles of more elementary new products. Very often the design of an object or a system responding to general specifications is formalized as a constrained optimization problem. Modeling and scientific computing are therefore very often used in combination with optimization methods
