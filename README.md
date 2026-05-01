# 🎨 Anime Face Generation using USE-CMHSA-GAN

## 📖 Overview

This project presents **USE-CMHSA-GAN**, an enhanced generative adversarial network designed for high-quality anime face synthesis.

The model extends the traditional DCGAN by integrating:

* **Upsampling Squeeze-and-Excitation (USE)** for channel-wise feature refinement
* **Channel-wise Multi-Head Self-Attention (CMHSA)** for capturing global dependencies

These improvements enable the generation of anime faces that are both **visually detailed** and **structurally consistent**.

---

## 🏗️ Architecture

![Architecture](architecture.png)

### 🔹 Generator

* Input: Latent vector (100×1×1)
* Dense layer → feature map initialization
* **USE Block**:

  * Applies Global Average Pooling
  * Channel reduction & expansion using 1×1 convolutions
  * Reweights feature importance
* **Deconvolution layers** for upsampling
* **CMHSA Attention**:

  * Captures long-range dependencies
  * Improves facial symmetry and coherence
* Residual skip connection for feature preservation
* Output: **3×64×64 generated image**

---

### 🔹 Discriminator

* 5 convolutional layers (stride 2)
* **Spectral Normalization** for training stability
* **LeakyReLU (0.2)** activations
* **Minibatch Standard Deviation** to reduce mode collapse
* PatchGAN output (local realism evaluation)

---

### 🔹 Loss & Optimization

* **Hinge Loss**:

  * L_real = relu(1 - D)
  * L_fake = relu(1 + D)
  * L_gen = -mean(D)
* Optimizer: Adam
* **EMA (Exponential Moving Average)** for smoother generator updates
* Data augmentation: Random horizontal flip

---

## ⚙️ Preprocessing Pipeline

* Resize to 64×64
* Center crop
* Convert to tensor
* Normalize to [-1, 1]

Dataset includes diverse variations in:

* Art styles
* Facial expressions
* Hair colors
* Accessories

---

## 📊 Results

* Achieved **FID Score: 38.75**
* Improved image quality compared to vanilla DCGAN
* Better structural consistency and feature clarity

---

## 🏆 Key Contributions

* Integrated **USE + CMHSA** into GAN architecture
* Improved feature prioritization and global coherence
* Implemented stable training using:

  * Spectral Normalization
  * DiffAugment
  * Hinge Loss
  * EMA

---

## ⚠️ Limitations

* Limited resolution (**64×64**)
* Unconditional generation (no control over attributes)
* Increased training time due to attention mechanisms

---

## 🛠️ Tech Stack

* Python
* PyTorch
* Deep Learning (GANs)

---

## ▶️ How to Run

```bash
git clone <your-repo-link>
cd <repo-name>
pip install -r requirements.txt
python train.py
```

---

## 🖼️ Sample Outputs

![Results](interfaceimage.png)

---

## 🚀 Future Work

* Conditional GAN for controllable generation
* Higher resolution outputs (128×128, 256×256)
* Training optimization for faster convergence

---

## 👩‍💻 Author

**Pranavi Nemalikanti**
