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
The objective of this step is to generate some acceleration and gyroscopic data to use in the training of the simulator.

#### Installation

The installation process is as follow : \

1. If you are working on a Windows WSL2 instance, follow the basic setup for Windows of the [official documentation of Donkey Car](http://docs.donkeycar.com/guide/host_pc/setup_windows/). On a Linux machine, this step can be safely skipped.
2. Install Miniconda3 on your machine. Some help can be found on the [Donkey Car documentation](http://docs.donkeycar.com/guide/host_pc/setup_ubuntu/) (Only run the commands on the first frame, the bash one).
3. Import the conda environment using the `environment.yml` file. To do that simply run the command `conda env create -f environment.yml` in the folder containing the file.
4. Run the `install.sh` file from the `simulator` folder. This should fetch and setup the Gym environment.
5. You should be good to go !

#### Running the simulator

To run the simulator and generate data, simply navigate to the scripts folder, and run the scripts from there. The generated data should be saved to the generated\_data folder.

#### Running the simulator without GUI

As of now we haven't found a convenient way of turning the GUI off. If you want to do it, head to `simulator/projects/gym-donkeycar/gym_donkeycar/envs/donkey_proc.py` and replae the line on line 24: 
`port_args = ["--port", str(port), "--host", str(host), "-logFile", "unitylog.txt", "-batchmode", "-nographics"]`

### 2. Signal Processing

#### 2.1 Rotation and Calibration

The rotation step ensures that the 3D data is aligned correctly by applying rotations along the x, y, and z axes. This step takes place before calibration . The function rotate_data applies all three previous rotations functions for each axys. Then, to find the best orientation, the calibrate function optimizes the angles and minimize the sum of the different angles after rotation.

The implementation is handled in calibration.py, where three rotation matrices are used with numpy.

#### 2.1 Denoising

This step contains the 5 available methods to denoise a signal. In the pipeline, this step takes place after the calibration and rotation of the axys. The files are used in the denoising.py file with the selected method. Here is the algorithm for each:

##### seuil.py
The file is used to denoise a signal in a Dataframe with the seuil method and the following formula: ``` np.mean(signal_x) + int(x_std) * np.std(signal_x) ```. For each value, if an axys value is less than the threshold then it is set to 0. The default value of x_std, y_std and z_std are 2. To use this method in denoising.py we call the function seuil_denoising()

##### auto\_corr.py
The file is used to denoise a signal in a Dataframe using a model that check its own signal at different intervals. There are no value to pass as arguments. To use this method in denoising.py we call the function auto_corr_denoising()

##### cross\_axys.py
The file is used to denoise a signal in a Dataframe using a model that denoise an axys using the correlation with the 
2 others. The target is the axys to denoise and we fit the 2 others.

##### fourrier.py
The file is used to denoise a signal in a Dataframe using fourrier. First, frequencies outside a range defined by a "cutoff" threshold are removed by setting them to zero. Then, the inverse Fourier transform is applied to reconstruct the signal with the filtered frequencies. The default value of the cutoff is 0.1.

##### square.py
The final method is fitting a signal to a polynomial model using the mean square error. The default value of x_degree, y_degree and z_degree are 2 like in the seuil method.

##### denoising.py

The recommanded way to test the denoising algorithms is to use the denoising.py and select the desired method. The default one is the Seuil method. In the pipeline, this step takes a panda Dataframe as an argument and the parameters of your method and gives another denoised panda Dataframe.

```denoising(algo_method, dataframe, mode, x, y, z, cutoff, method)```

Here are the arguments values:

algo_method is the algorithm to denoise the signal. There are 5 methods, AutoCorr, Cross-axys, Fourrier, Seuil, Square. Seuil is the default one, for more explanation you can check the README in the denoising directory.

dataframe is the signal passed in the pipeline. It contains 3 columns for each axys, accel_x, accel_y and accel_z.

For mode, there are 3 modes for each algorithm:
- "filter" to keep the 3 axys
- "mean" to fuse the denoised axys using the mean for each value.
- "norm" to fuse the denoised axys using the norm method : sqrt(x^2 + y^2 + z^2)

x, y and z are used in the seuil and square methods, the default values are 2.

cutoff is used in the fourrier method, the default value is 0,1.

For method, there are 3 methods in this file:
- "show" to show the denoised signal.
- "save" to save the denoised signal in a csv file.
- "skip" to pass directly the dataframe to the next step of the pipeline.


### 3. Classifier
Dans cette partie, deux modèles sont utilisés :
- **RandomForestClassifier** pour la classification supervisée
- **IsolationForest** pour la détection d'anomalies

Les données sont extraites à partir de fichiers JSON contenant des relevés de capteurs et une étiquette indiquant la présence ou non d'un crash. Des fonctionnalités d'hyperparamétrage et d'équilibrage des classes sont également disponibles.

---

#### Prérequis

- Python 3.x
- Bibliothèques : `numpy`, `pandas`, `scikit-learn`, `joblib`

Installez les dépendances avec la commande :
```bash
pip install numpy pandas scikit-learn joblib
```

---

#### Structure des Données

Les fichiers JSON d'entraînement doivent suivre cette structure :
```json
{
  "data": [
    {"accel": [x, y, z]},
    ...
  ],
  "iscrash": true | false
}
```

Les fichiers CSV de test doivent contenir les colonnes suivantes :
- `X (m/s²)`
- `Y (m/s²)`
- `Z (m/s²)`

---

#### Utilisation des Fonctions Principales

##### Entraînement du Modèle : `load_and_train`

```python
from votre_script import load_and_train

clf, scaler = load_and_train(
    folder_path='chemin/vers/donnees',
    pourcent_accident=0.1,
    save_model=True,
    model_name='trained_model_Random_forest.joblib'
)
```

**Arguments :**
- `folder_path` : Chemin vers le dossier contenant les fichiers JSON
- `pourcent_accident` : Proportion de données "crash" souhaitée
- `save_model` : Sauvegarde du modèle après entraînement
- `model_name` : Nom du fichier du modèle sauvegardé

---

##### Test d'un Fichier : `test_file`

```python
from votre_script import test_file

test_file(
    file_path='chemin/vers/fichier_test.csv',
    scaler=scaler,
    clf=clf,
    threshold=0.7
)
```

**Arguments :**
- `file_path` : Chemin vers le fichier CSV à tester
- `scaler` : StandardScaler utilisé pour la normalisation
- `clf` : Modèle Random Forest entraîné
- `threshold` : Seuil de probabilité pour prédire un crash

---

#### Recherche d'Hyperparamètres

##### Pour Random Forest

```python
from votre_script import hyperparameter_search_Random_forest

best_model, best_params = hyperparameter_search_Random_forest(
    folder_path='chemin/vers/donnees'
)
```

##### Pour Isolation Forest

```python
from votre_script import hyperparameter_search_outlier

best_model, best_params = hyperparameter_search_outlier(
    folder_path='chemin/vers/donnees'
)
```

---

#### Résultats et Évaluation

Les performances sont évaluées via :
- Rapport de classification : Précision, Rappel, F1-Score
- Matrice de confusion

---

#### Sauvegarde des Modèles

Les modèles entraînés sont sauvegardés au format `.joblib` avec le scaler associé.

### 4. CLI (Command-Line Interface)
TODO


---

This Wiki will guide you through:
- **Installation**: How to set up your environment.
- **Usage**: How to launch and operate the main features.
- **Configuration**: How to adjust settings to fit your needs.
- **Code Architecture**: Detailed explanations of each module and their interactions.

Enjoy exploring the Wiki and learning more about PFEE-Munic-2025!
