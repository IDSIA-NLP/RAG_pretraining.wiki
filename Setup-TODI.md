
- [Setup TODI](#setup-todi)
  - [General Notes](#general-notes)
  - [Environment](#environment)
    - [Prerequisites.](#prerequisites)
    - [Setup podman.](#setup-podman)
    - [Modify the NGC container.](#modify-the-ngc-container)
    - [Set up an EDF.](#set-up-an-edf)
  - [File System](#file-system)

## General Notes
- We use ARM architecture (Arm V9.0 ISA compliant aarch64)

## Environment

....

### Prerequisites.
This tutorial assumes you are able to access `todi` via SSH. It is also recommended to follow the previously linked tutorial, as this will build up from it.

### Setup podman.
Edit your `$HOME/.config/containers/storage.conf` according to the following minimal template:

```ini
[storage]
  driver = "overlay"
  runroot = "/dev/shm/$USER/runroot"
  graphroot = "/dev/shm/$USER/root"
 
[storage.options.overlay]
  mount_program = "/usr/bin/fuse-overlayfs-1.13"
```

### Modify the NGC container.
If you want to build the container image from scratch, follow the next instructions. Otherwise, jump straight to the next step.
Here, we assume we are already in a compute node (run `srun --pty bash` to get one interactive session). In this case, we will be creating the dockerfile in `$SCRATCH/container-image/instruct-retro/Dockerfile`. These are the contents of the dockerfile:

```Dockerfile
FROM nvcr.io/nvidia/pytorch:24.04-py3

# Update flash-attn.
RUN pip install --upgrade --no-build-isolation flash-attn==2.5.8

# Install the rest of dependencies.
RUN pip install \
    datasets \
    transformers \
    wandb \
    dacite \
    pyyaml \
    numpy \
    packaging \
    safetensors \
    tqdm \
    wikiextractor \
    faiss-gpu \
    sentencepiece \
    nltk \
    h5py
```


Then build and import the container.

```bash
cd $SCRATCH/container-image/instruct-retro
podman build -t instruct-retro:v1.0 .
enroot import -x mount -o instruct-retro-v1.0.sqsh podman://instruct-retro:v1.0
```

Now exit the interactive session by running exit.

### Set up an EDF.
See the previous tutorial for context. In this case, the edf will be at `$HOME/.edf/instruct-retro.toml` and will have the following contents:

```ini
image = "/capstor/scratch/cscs/[USERNAME]/container-image/instruct-retro/instruct-retro-v1.0.sqsh"
mounts = ["/capstor", "/users"]
workdir = "/users/[USERNAME]/"
writable = true

[annotations]
com.hooks.aws_ofi_nccl.enabled = "true"
com.hooks.aws_ofi_nccl.variant = "cuda12"

[env]
FI_CXI_DISABLE_HOST_REGISTER = "1"
FI_MR_CACHE_MONITOR = "userfaultfd"
NCCL_DEBUG = "INFO"
```
Note that, if you built your own container image, you will need to modify the image path.

...
  


## File System
https://confluence.cscs.ch/display/KB/File+Systems