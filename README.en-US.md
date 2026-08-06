

# Stain Normalization

 ## 1. Summary of Pathology Staining Tools
 |Tool|Overview|
 |-|:---|
 |[StainTools](https://github.com/Peter554/StainTools)|Provides three classic normalization tools: Reinhard, Macenko, and Vahadane.|
 |[Stainlib](https://github.com/sebastianffx/stainlib)|Includes Vahadane, Macenko, and Reinhard, along with a [residual flow](https://github.com/sara-nl/color-information) for reversible generative modeling, offering 4 stain normalization methods. It also contains color enhancement and classification methods commonly used for tissue image input libraries and H&E stained regions. Note: Stainlib's stain normalization implements three methods that can be directly used via StainTools.|
 |[|[HistoCartography](https://github.com/histocartography/histocartography)|Macenko and Vahadane, 2 stain normalization methods. It includes a pipeline runner that allows predefining pipeline steps along with load/save utilities, facilitating integration and reducing duplicate code. Examples are limited; further adaptation to deep learning models is needed.|
|[FalseColor-Python](https://github.com/serrob23/falsecolor)|Adjusts to the median of HSV color properties in virtual H&E images. Based on lens-free digital pathology images from fluorescence. Application scope is limited.|
|[Histolab](https://github.com/histolab/histolab)|Reinhard, Macenko, and Vahadane, 3 methods. Histolab aims to handle WSIs, automatically detect tissue, and retrieve information tiles, which can be integrated into deep learning pipelines. However, the stain normalization module is still under development.|
|[HistomicsTK](https://github.com/DigitalSlideArchive/HistomicsTK)|Reinhard and Macenko, 2 methods. Provides classic normalization, segmentation, and classification. Provided tools are limited.|
|[QuPath](https://github.com/qupath/qupath)|Provides the color deconvolution method introduced by Ruifrok and Johnston. QuPath offers a powerful set of tools for handling WSI images. The downside is the lack of a Python interface; it is written in Java, making it difficult to integrate into current deep learning frameworks, though its methodology is worth learning for projects.|
|[CellProfiler](https://github.com/CellProfiler/CellProfiler)|CellProfiler is a free open-source software designed to enable biologists to automatically quantify phenotypes in thousands of images without requiring training in computer vision or programming.|
----
## 2. Stain Normalization Literature & Code

 1. **2016, Structure-Preserving Color Normalization and SparseStain Separation for Histological Images**

	This paper provides a detailed introduction to SNMF, SPCN, and accelerated stain color basis estimation schemes based on block implementation. **MATLAB-based,** [Code Link](https://github.com/abhishekvahadane/CodeRelease_ColorNormalization)

2. **2019, STAINGAN: STAIN STYLE TRANSFER FOR DIGITAL HISTOLOGICAL IMAGES**
Evaluates our model against advanced methods by Reinhard, Macenko, Khan, and Vahadane. The code is inspired by [pytorch-DCGAN](https://github.com/pytorch/examples/tree/master/dcgan) and [CycleGAN](https://github.com/junyanz/CycleGAN). [Code Link](https://github.com/xtarx/StainGAN)


3. **2019, Fast GPU-Enabled Color Normalization of Whole Slide Images in Digital Pathology**
This paper improves upon the Structure-Preserving Color Normalization (SPCN) algorithm. 1) SPCN occasionally makes errors in color basis estimation, leading to artifacts such as exchanging color basis vectors between stains or adding color tints to the background where no tissue exists. 2) Due to long runtime, reliance on proprietary software platforms and libraries, and inability to automatically process WSIs, the original SPCN code cannot be easily used on gigapixel whole slide images (WSIs). The software has been completely rewritten to automatically process images of any size in popular WSI formats. [Code Link](https://github.com/MEDAL-IITB/Fast_WSI_Color_Norm)

4. **2020, Pix2Pix-based Stain-to-Stain Translation: A Solution for Robust Stain Normalization in Histopathology Images Analysis**
 The Stain-to-Stain Translation (STST) method is used for stain normalization of hematoxylin and eosin (H&E) stained histopathological images. It not only learns specific color distributions but also preserves corresponding histopathological patterns. We perform the translation process based on the "pix2pix" framework, which uses conditional generative adversarial networks (cGAN). [Code Link](https://github.com/pegahsalehi/Stain-to-Stain-Translation)
 5. **2021, Blind color deconvolution, normalization, and classification of histological images using general super Gaussian priors and Bayesian inference**
 Compares the proposed SG framework with commonly used (B)CD methods in the literature: the classic non-blind CD method by Ruifrok and Johnston, as well as the BCD methods by Macenko et al., Vahadane et al., Alsubaie et al., Hidalgo-Gavira et al. [25], Pérez-Bueno et al., and Zheng et al. Denoted as RUI, MAC, VAH, ALS, HID, PER, and ZHE, respectively. **MATLAB-based,** [Code Link](https://github.com/vipgugr)
 6. **2021, SA-GAN: Stain Acclimation Generative Adversarial Network for Histopathology Image Analysis**
 In stain normalization, many methods rely on a single reference image rather than incorporating the color distribution of the entire dataset. In this paper, a new machine learning-based model is designed that leverages the entire dataset distribution and color statistics of a single target image, rather than relying solely on that single target image. [Code Link](https://github.com/tasleem-hello/SA-GAN/tree/main)
 7. **2021, StainNet: A Fast and Robust Stain Normalization Network** 
Uses distillation learning to reduce the complexity of deep learning methods and employs a fast and robust network named StainNet to learn the color mapping between source and target images. StainNet can learn color mapping relationships from the entire dataset and adjust color values in a pixel-to-pixel manner. This pixel-to-pixel approach limits network size and avoids artifacts in style transfer. Results on cytology and histopathology datasets show that StainNet can achieve performance comparable to deep learning-based methods. Computational results indicate that StainNet is over 40 times faster than StainGAN, capable of normalizing 100,000 x 100,000 slide images in 40 seconds. [Code Link](https://github.com/khtao/StainNet)

8. **2021, Single image super-resolution for whole slide image using convolutional neural networks and self-supervised color normalization**
 A deep learning-based method that leverages single image super-resolution (SISR) to reconstruct high-resolution histological images from low-resolution inputs. Furthermore, a self-supervised color normalization method is proposed to remove stain variation artifacts. Comprehensive evaluations demonstrate that by combining color normalization methods, the SISR framework can generalize well to unseen data collected from other patient tissue cohorts. [Code Link](https://github.com/uw-loci/demo_wsi_superres)
9. **2021, Self-Attentive Adversarial Stain Normalization**
 Traditional stain normalization and color enhancement strategies can address human-level biases. However, deep learning models can easily decompose the linear transformations used in these methods, leading to unnecessary biases and a lack of generalization. To address these limitations, this paper proposes a Self-Attentive Adversarial Stain Normalization (SAASN) method that normalizes multiple stain appearances into a common domain. [Code Link](https://github.com/4m4n5/saasn-stain-normalization)
10. **2021, Normalization of HE-stained histological images using cycle consistent generative adversarial networks**
 Investigates the potential of CycleGAN (Cycle-Consistent Generative Adversarial Networks) for color normalization in hematoxylin-eosin (H&E) stained histological images, utilizing daily clinical data while considering the variability of internal staining protocol changes. [Code Link](https://github.com/m4ln/stainTransfer_CycleGAN_pytorch)
11. **2022, RandStainNA: Learning Stain-Agnostic Features from Histology Slides by Bridging Stain Augmentation and Normalization**
 RandStainNA supports stain normalization across various color spaces including HED, HSV, and LAB. It employs the **Reinhard** method for stain normalization. [Code Link](https://github.com/yiqings/RandStainNA)
12. **2022, Staining condition visualization in digital histopathological whole-slide images**
 Due to the massive data volume, analyzing the staining conditions of gigapixel whole slide images (WSIs) is challenging. In this study, we propose an intuitive method to visualize the color style of H&E stained WSIs, which is scalable to large real-world cohorts. To this end, a [representative color palette is obtained using the k-means clustering method at the sliding window level](https://github.com/Dilan1020/PyColorPalette), and the pairwise distances between palettes are formulated as an assignment problem. Finally, we use the Multidimensional Scaling (MDS) algorithm to embed WSIs into 2D space, obtaining a [2D embedding](%28https://github.%20com/lab-robotics-unipv/mds_experiments) suitable for visualization. You can use this tool to visualize the staining (i.e., color) patterns of hundreds to thousands of images. [Code Link](https://github.com/jiaoyiping630/Stain_visualization)
13. **2022, StainCUT: Stain Normalization with Contrastive Learning**
 A deep learning solution based on contrastive learning to transfer from one stain style to another: StainCUT. This method does not require selecting a reference framework or paired images of different stains to learn the mapping between stain distributions. Furthermore, it does not rely on CycleGAN methods, making this approach highly efficient in terms of memory consumption and runtime. [Code Link](https://github.com/abhishekvahadane/CodeRelease_ColorNormalization)
---
## 3. Image Quality Assessment
### Perceptual Similarity
[Code Link](https://github.com/richzhang/PerceptualSimilarity)
## HistoQC
HistoQC is an open-source quality control tool for digital pathology slides, [Code Link](https://github.com/choosehappy/HistoQC)
"HistoQC: An open-source quality control tool for digital pathology slides", Janowczyk A., Zuo R., Gilmore H., Feldman M., Madabhushi A., JCO Clinical Cancer Informatics, 2019

"Evaluation of a computerized quantitative quality control tool for kidney whole slide image biopsies", Chen Y., Zee J., Smith A., Jayapandian C., Hodgin J., Howell D., Palmer M., Thomas D., Cassol C., Farris A., Perkinson K., Madabhushi A., Barisoni L., Janowczyk A., The Journal of Pathology, 2020
## SSIM
[Code Link](https://github.com/w13b3/SSIM-py)
## FID Score
FID is a measure of similarity between two image datasets. It has been proven to be highly correlated with human judgments of visual quality and is most commonly used to evaluate the quality of GAN-generated samples. FID is calculated by computing the Fréchet distance between two Gaussian distributions fitted to the feature representations of the Inception network. [Code Link](https://github.com/mseitzer/pytorch-fid)

## 4. Others
Stain Separation and Normalization
[MATLAB Code Link](https://github.com/mitkovetta/staining-normalization)[Python Code Link](https://github.com/mitkovetta/staining-normalization)
Originally published on the 2013 Mitosis Detection Algorithm Evaluation Challenge website (http://amida13.isi.uu.nl), "A Method for Normalizing Histology Slides for Quantitative Analysis", M. Macenko, M. Niethammer, J.S. Marron, D. Borland, J.T. Woosley, C. Xiaojun, C. Schmitt, N.E. Thomas, IEEE ISBI, 2009. dx.doi.org/10.1109/ISBI.2009.5193250

### POT: Python Optimal Transport
Several Python libraries provide solvers for optimal transport-related optimization problems in signals, image processing, and machine learning. [Code Link](https://github.com/PythonOT/POT)

---
Continuously updating and organizing...
