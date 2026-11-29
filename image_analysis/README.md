# Notes on the Convolutional Neural Network notebook

Due to the size of the dataset required for CNN training and validation, the CNN notebook is currently intended to be run on a local machine.
It will not work as-is on the JupyterHub site.
Instructions for downloading and extracting the dataset are below in case you are interested in running this notebook on your local computer.

Included in this repo is a `requirements.txt` file for setting up a local Python environment via `pip`.
In a terminal window, this can be done with:

```
python -m venv venv
source ./venv/bin/activate
pip install -r requirements.txt
```

You will then be able to run a local jupyter by typing `jupyter notebook`.

(Note: If you are on Windows, simply running `./venv/bin/activate.bat` should be sufficient in the second step.)

## Data Sources

For the Convolutional Neural Network notebook, the dataset can be found in the UB Box folder associated with this lecture.
You will need a way to expand the `oral_cavity_nuclei.tar.gz` file inside the `data` directory, which can be done using native tools on Windows, Mac, and Linux.

You should end up with a folder structure that looks similar to this:

```
```
```
image_analysis
|- data
   |- oral_cavity_nuclei
      |- testing
      |  |- nonnuclei
      |  |- nuclei
      |- training
      |  |- nonnuclei
      |  |- nuclei
...
```

Inside each of the `nonnuclei` and `nuclei` folders should be a set of files ending in `.png`.

