Il progetto è organizzato in due cartelle principali:
Dataset/: Contiene il file compresso del dataset MIT-BIH.
Notebook/: Include tutti gli script numerati in ordine di esecuzione e i file generati durante le varie fasi del progetto.

1)Dettaglio delle Cartelle:

Dataset/
mitbih.zip: Archivio contenente il dataset MIT-BIH Arrhythmia Database, da estrarre prima di procedere.

Notebook/
00_Estrazione_Dataset.ipynb: Script per estrarre il dataset.
01_PreProcessing_Binario.ipynb: Script per il preprocessing dei dati binari.
02_Cnn_Binario.ipynb: Script per l'addestramento del modello binario.
03_Preprocessing_Multiclass.ipynb: Script per il preprocessing dei dati multiclasse.
04_Cnn_Multiclass.ipynb: Script per l'addestramento del modello multiclasse.
File generati:
File .npy (dati preprocessati per il training e test)
Modelli salvati (cnn_binary_model_final_tuned.h5, ecc.)

2)Procedura di Esecuzione
Estrazione del Dataset
Esegui lo script 00_Estrazione_Dataset.ipynb per estrarre i file del dataset MIT-BIH.
Assicurati che l'archivio mitbih.zip si trovi nella directory Dataset/.

Modello Binario:
Esegui 01_PreProcessing_Binario.ipynb per preprocessare i dati per il modello binario:

Generazione dei file:
train_features_binary_balanced_augmented.npy
labels_binary_balanced_augmented.npy
test_features_binary.npy
test_labels_binary.npy

Esegui 02_Cnn_Binario.ipynb per addestrare il modello binario:

Include addestramento iniziale e fine-tuning
Salva i modelli:
cnn_binary_model_initial.h5
cnn_binary_model_final_tuned.h5

Modello Multiclasse:
Esegui 03_Preprocessing_Multiclass.ipynb per preprocessare i dati per il modello multiclasse.
File generati:

train_features.npy
labels.npy
test_features.npy
test_labels.npy

Modello Multiclasse:
Esegui 04_Cnn_Multiclass.ipynb per addestrare il modello multiclasse.
Modello salvato: cnn_model_final.h5

3)Requisiti Generali
Per eseguire il progetto, è richiesto il seguente ambiente:

Versione di Python
Python 3.8.19 

Librerie Python
Ecco l'elenco completo delle librerie necessarie con le relative versioni:

TensorFlow==2.10.0
Keras==2.10.0
NumPy==1.24.3
Scikit-learn==1.3.2
WFDB==4.1.2
PyWavelets==1.4.1
Imbalanced-learn==0.12.4
Matplotlib==3.7.5
