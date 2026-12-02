# GaMDiff
GaMDiff: Look-Standardized Gamma Diffusion for SAR Image Despeckling
This repository accompanies the paper:
GaMDiff: Multi-Look SAR Image Despeckling via Look-Standardized Gamma Diffusion and Local-to-Nonlocal Structure Modeling

👥 Authors
Wenfei Zhang, Yongxiang Yao*, Peihao Wu, Ruipeng Zhao, Bohan Sun, Yi Wan, Yongjun Zhang*
School of Remote Sensing and Information Engineering, Wuhan University, Wuhan 430079, China
📧 Corresponding authors
Yongxiang Yao: yaoyongxiang@whu.edu.cn
Yongjun Zhang: zhangyj@whu.edu.cn

📌 Overview
Speckle in synthetic aperture radar (SAR) intensity images is multiplicative and signal-dependent. Its statistical properties vary with the number of looks, while its local fluctuations can obscure edges, narrow boundaries, and strong scattering structures.
We propose GaMDiff, a SAR image despeckling framework that combines look-standardized Gamma diffusion with local-to-nonlocal structure modeling.
GaMDiff predicts the logarithmic restoration gain and normalizes it using look-dependent theoretical moments. A centered Gamma forward process and a Beta-based reverse update organize progressive recovery. A shared restoration backbone combines local intensity differences, regional context, and nonlocal feature interactions to recover image structure.

✨ Key Contributions
1️⃣ Look-Standardized Gamma Diffusion
•	Defines the restoration target as the logarithmic gain between clean and observed intensities.
•	Uses theoretical look-dependent means and variances to align target scales across noise levels.
•	Constructs a centered Gamma forward process with directly sampleable marginal distributions.
•	Uses Gamma-mass decomposition and Beta conditional means for reverse updates.
•	Applies a smooth feasibility mapping to maintain positive recovered Gamma mass.
2️⃣ Local-to-Nonlocal Structure Modeling
•	Uses pixel difference convolution to extract local intensity variations and boundary cues.
•	Combines windowed Mamba and attention to model regional structural relationships.
•	Uses adaptive nonlocal feature routing to connect spatially separated, similar features.
•	Shares network parameters across reverse steps.

🎯 Observation-Guided Recovery and Progressive Training
A fixed observation reference guides bounded state corrections during recovery. Training combines forward-process states, independent terminal initialization, and progressively introduced model-generated trajectories.
The recovered log-gain is converted to image intensity through multiplicative reconstruction, followed by bounded detail compensation.

🗂️ Evaluation Data
🧪 Simulated Multiplicative Speckle
•	300 reference images
•	Five numbers of looks: L = 1, 2, 4, 8, and 10
•	1,500 evaluation samples
•	Unit-mean Gamma multiplicative speckle
•	Evaluation using PSNR and SSIM
Grayscale optical images provide the clean references for this controlled simulation benchmark.
🛰️ Real SAR Images
The real-data evaluation includes 900 SAR images from three sensors:
Sensor	Number of images	Displayed scene types
Sentinel-1	300	Urban, farmland, suburban
GF-3	300	Urban, fields, suburban
Capella	300	Urban, forest, suburban
Real-data evaluation combines ENL, ΔTCR, MoR, M-index, directional EPD-ROA, and visual comparisons.
📊 Experimental Results
GaMDiff is compared with eight representative methods: SAR-BM3D, SAR-CNN, SAR-Transformer, SAR-DDPM, HWformer, MTCSAR, Pixel2Pixel, and SDS-SAR.
On the simulated benchmark, GaMDiff achieves the highest test-set average PSNR and SSIM among the compared methods at each evaluated number of looks.
Metric	Average across five look settings
PSNR	27.3198 dB
SSIM	0.7679
Compared with the single-frame adaptation of MTCSAR, GaMDiff improves PSNR by 0.07–0.50 dB and SSIM by 0.0033–0.0180 across the five look settings.
On real SAR data, GaMDiff achieves the lowest ΔTCR on all three sensor datasets and directional EPD-ROA values closest to 1 on Sentinel-1 and Capella.
⚙️ Model and Inference
•	Trainable parameters: approximately 3.733 million
•	Default reverse updates: 10
•	Inputs: a speckled SAR intensity image and its number-of-looks condition
•	Output: a despeckled intensity image
The same trained model supports fewer reverse updates by selecting intermediate time nodes, without retraining.
🔧 Code Availability
🚧 The source code, pretrained models, and evaluation instructions are planned for public release after paper acceptance.
Release updates will be announced in this repository. For research inquiries, please contact the corresponding authors.
📜 Citation
Publication details will be updated when available. The following entry can be used to identify the manuscript:
@unpublished{zhang2026gamdiff,
  title={GaMDiff: Multi-Look SAR Image Despeckling via Look-Standardized Gamma Diffusion and Local-to-Nonlocal Structure Modeling},
  author={Zhang, Wenfei and Yao, Yongxiang and Wu, Peihao and Zhao, Ruipeng and Sun, Bohan and Wan, Yi and Zhang, Yongjun},
  year={2026},
  note={Manuscript}
}
