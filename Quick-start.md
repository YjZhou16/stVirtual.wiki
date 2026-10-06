# Quick start

[Notebook tutorial](https://stVirtual-tutorial.readthedocs.io/en/latest/docs/quickstart.html).

**Recommended memory for the Mbrain example: at least 64 GB RAM and 24 GB GPU memory.**

## 1. Install

```bash
git clone https://github.com/YjZhou16/stVirtual.git
cd stVirtual
conda create -n stvirtual python=3.12.11 -y
conda activate stvirtual
pip install -r requirements.txt
source env/activate.sh
```

[Installation details](https://github.com/YjZhou16/stVirtual/blob/main/README.md#installation).

<a id="mbrain-example"></a>

## 2. Input data

Download the four H5AD files from [CBMSTA Stereo-seq data](https://db.cngb.org/stomics/cbmsta/download/) and place them here:

```text
experiments/Mbrain/data/
    Mouse1_T168.h5ad
    Mouse1_T169.h5ad
    Mouse1_T170.h5ad
    Mouse1_T171.h5ad
```

## 3. Edit config

Edit [experiments/Mbrain/config.yaml](https://github.com/YjZhou16/stVirtual/blob/main/experiments/Mbrain/config.yaml):

```yaml
data_root: data
route_ids: [T168, T170]
```

## 4. Run notebooks

Open the notebooks locally, select the **stvirtual** environment as the kernel, and run them in order:

1. [preprocess.ipynb](https://github.com/YjZhou16/stVirtual/blob/main/experiments/Mbrain/preprocess.ipynb)
2. [decoder.ipynb](https://github.com/YjZhou16/stVirtual/blob/main/experiments/Mbrain/decoder.ipynb)
3. [train.ipynb](https://github.com/YjZhou16/stVirtual/blob/main/experiments/Mbrain/train.ipynb)

## 5. Results

Simulation files: `experiments/Mbrain/artifacts/results/simulation/T168_to_T170/`.

Run the last cell of `train.ipynb`, then open `experiments/Mbrain/artifacts/results/overview/T168_to_T170.png`.

Other datasets: [3D tissue reconstruction](https://github.com/YjZhou16/stVirtual/wiki/3D-tissue-reconstruction), [development across time](https://github.com/YjZhou16/stVirtual/wiki/Developmental-reconstruction-across-time), [cancer progression](https://github.com/YjZhou16/stVirtual/wiki/Cancer-progression-across-stages), and [4D development](https://github.com/YjZhou16/stVirtual/wiki/4D-spatiotemporal-development-reconstruction).
