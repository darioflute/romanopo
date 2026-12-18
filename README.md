# Office of Public Outreach images with the Nancy Grace Roman telescope

This repository contains a set of useful codes created to improve the reduction and coaddition of observations made with the Nancy Grace Roman telescope for OPO, the Office of Public Outreach.

## Installation


# Environment

This section describes how the environment for simulations and data reduction was created.

## PSF data

First, download the latest PSF using the link in https://stpsf.readthedocs.io/en/latest/installation.html
```
mkdir ~/data
cd ~/data
tar xvfz ~/Download/stpsf-data-LATEST.tar.gz 
```
By unarchiving the file stpsf-data-LATEST.tar.gz the directory stpsf-data is created inside the directory data.

## Cache directory

In this directory RomanCal will store files from the CRDS

```
mkdir ~/data/crds_cache
```

## Conda environment

After cloning the distribution locally:

git clone git@github.com:darioflute/romanopo.git

Do the following:

cd romanopo

conda env create -f environment.yml

conda activate romanopo

Install the package:

pip install -e .

To exit the environment:

conda deactivate romanopo

If you decide to remove this environment:

conda remove -n romanopo --all

answering "y" to the two questions.