# Installation

## Software dependencies

SpaDA-GAT uses Python 3.10, TensorFlow 2.10, Scanpy and an R dependency for mclust. We recommend using a separate conda environment.

Create and activate the environment:

```bash
conda create -n spadagat python=3.10
conda activate spadagat
```

SpaDA-GAT/SpaDAGAT.py calls the R package mclust through rpy2. Install R and mclust:

```bash
conda install -c conda-forge r-base=4.3.1 r-mclust
```

If rpy2 cannot find R, set R_HOME before importing SpaDA-GAT, for example:

```bash
export R_HOME=/path/to/lib/R
```

On Windows, use set R_HOME=C:\path\to\R instead.

## Installation

Download the SpaDA-GAT code from [GitHub](https://github.com/chriszhou1312/SpaDA-GAT) and install the Python dependencies from the requirements.txt file in the repository root:

```bash
git clone https://github.com/chriszhou1312/SpaDA-GAT.git
cd SpaDA-GAT
pip install -r requirements.txt
```

SpaDA-GAT imports tensorflow.compat.v1 and uses graph-mode placeholders and sessions. Disable eager execution before importing SpaDA-GAT in your analysis script:

```python
import tensorflow.compat.v1 as tf
tf.disable_eager_execution()
```

To verify the installation, run:

```bash
python -c "import scanpy, anndata, tensorflow, rpy2; print('OK')"
```
