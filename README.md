# `conda-intel-env.sh`

A helper script to create **Intel-based Conda environments on Apple Silicon
hardware**. This is useful when packages are not available for the `osx-arm64`
architecture or when you need full compatibility with Intel-based builds.

The script wraps `conda` or `mamba` commands to ensure that the environment is
created using `osx-64` (Intel) packages, even when running on an Apple Silicon
Mac. Any subsequent commands run inside the environment will also utilise
Intel-based packages.

## Features

- Creates the environment with `CONDA_SUBDIR=osx-64`.
- Works with both `conda` and `mamba`.
- Supports environment creation by **name**, **prefix**, or from an
  **environment YAML file**.
- Ensures that the created environment is configured to always use Intel
  (`osx-64`) packages for future installations.

## Installation

Clone this repository and place the `conda-intel-env.sh` script in your `PATH`,
for example:

```bash
git clone git@github.com:fasterius/conda-intel-env.git
cp conda-intel-env/conda-intel-env.sh ~/.local/bin/
```

## Usage

The script takes a full Conda or Mamba command as argument. Below are common
usage patterns:

### Create an environment by name with Conda

```bash
conda-intel-env.sh conda create -n my-env python=3.10
```

### Create an environment by prefix and YAML file with Mamba

```bash
conda-intel-env.sh mamba env create -p ./my-env -f my-env.yml
```

### Create from the default YAML file with Mamba

```bash
conda-intel-env.sh mamba env create
```
