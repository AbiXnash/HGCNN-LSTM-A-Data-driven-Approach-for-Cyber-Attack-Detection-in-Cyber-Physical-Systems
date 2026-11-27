# HGCNN-LSTM: A Data-driven Approach for Cyber Attack Detection in Cyber-Physical Systems

Research notebooks for detecting cyber attacks in cyber-physical systems (CPS), using the
[SWaT](https://itrust.sutd.edu.sg/itrust-labs_datasets/dataset_info/) (Secure Water Treatment) attack dataset. The
notebooks build and compare convolutional, LSTM and hybrid CNN-LSTM models for the work named HGCNN-LSTM.

## Notebooks

| Notebook | What it does | Saved result |
|----------|--------------|--------------|
| `SWAT_CNN.ipynb` | 1-D CNN classifier | accuracy 0.994, F-score 0.994 |
| `SWAT_LSTM.ipynb` | LSTM classifier | |
| `SWAT1.ipynb` | Hybrid Conv1D + LSTM, with oversampling for the attack class | test accuracy 0.96 |
| `SWAT_Final.ipynb` | Final hybrid Conv1D + MaxPooling + LSTM model and evaluation | |

All of them use Keras / TensorFlow, scikit-learn and imbalanced-learn, and plot training curves and confusion
matrices.

## Data

`SWaT_Dataset_Attack_v0.csv` isn't included. SWaT is available on request from
[iTrust, SUTD](https://itrust.sutd.edu.sg/itrust-labs_datasets/). The notebooks read it from Google Drive
(`/content/drive/MyDrive/...`) in Colab.

## Run it

Open a notebook in [Google Colab](https://colab.research.google.com/), put the CSV in your Drive at the path the
notebook reads (or change the path), and run the cells. Locally:

```bash
pip install tensorflow keras pandas numpy scikit-learn imbalanced-learn matplotlib seaborn jupyter
jupyter notebook
```

## Licence

MIT, see [LICENSE](LICENSE).
