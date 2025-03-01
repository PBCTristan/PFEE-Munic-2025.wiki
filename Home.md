Welcome to the PFEE-Munic-2025 Wiki!

This project is now finalized. PFEE-Munic-2025 was designed to process and analyze signals through a complete data processing pipeline. This Wiki not only covers how to install, use, and configure the system, but also explains the architecture of the code and the role of each module.

## Table of Contents

- [Installation](Installation)
- [Usage](Usage)
- [Configuration](Configuration)
- [Code Architecture](Code-Architecture)

---

## Project Overview

The PFEE-Munic-2025 project consists of several complementary modules that work together to transform raw data into actionable information. Here’s an overview of the main components:

### 1. Simulator
TODO

### 2. Signal Processing

### 2.1 Denoising

This step contains the 5 available methods to denoise a signal. In the pipeline, this step takes place after the calibration and rotation of the axys. The files are used in the denoising.py file with the selected method. Here is the algorithm for each:

# seuil.py
The file is used to denoise a signal in a Dataframe with the seuil method and the following formula: ``` np.mean(signal_x) + int(x_std) * np.std(signal_x) ```. For each value, if an axys value is less than the threshold then it is set to 0. The default value of x_std, y_std and z_std are 2. To use this method in denoising.py we call the function seuil_denoising()

# auto\_corr.py
The file is used to denoise a signal in a Dataframe using a model that check its own signal at different intervals. There are no value to pass as arguments. To use this method in denoising.py we call the function auto_corr_denoising()

# cross\_axys.py
The file is used to denoise a signal in a Dataframe using a model that denoise an axys using the correlation with the 
2 others. The target is the axys to denoise and we fit the 2 others.

# fourrier.py
The file is used to denoise a signal in a Dataframe using fourrier. First, frequencies outside a range defined by a "cutoff" threshold are removed by setting them to zero. Then, the inverse Fourier transform is applied to reconstruct the signal with the filtered frequencies. The default value of the cutoff is 0.1.

# square.py
The final method is fitting a signal to a polynomial model using the mean square error. The default value of x_degree, y_degree and z_degree are 2 like in the seuil method.

### 3. Classifier
TODO

### 4. CLI (Command-Line Interface)
TODO


---

This Wiki will guide you through:
- **Installation**: How to set up your environment.
- **Usage**: How to launch and operate the main features.
- **Configuration**: How to adjust settings to fit your needs.
- **Code Architecture**: Detailed explanations of each module and their interactions.

Enjoy exploring the Wiki and learning more about PFEE-Munic-2025!
