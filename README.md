# HPCTrainingDock

Scripts and Dockerfiles for installing and testing AMD GPU software stacks (ROCm and the libraries, compilers and frameworks built on top of it) either inside a container or directly on a bare system. The same install scripts drive both paths, so you can rehearse an installation in a container before running it on real hardware.

This repository is a fork of the upstream AMD project `amd/HPCTrainingDock`. Links below point at files in this repository; where something refers to the upstream project it is labelled as such.

## What is in the repository

| Path | Contents |
| --- | --- |
| `build-docker.sh` | Builds the training container images. |
| `runTraining.sh` | Helper script kept at the repo root for running the training container. |
| `test-docker-release.sh` | Script for testing a built container release. |
| `bare_system/` | Bare metal install path: `main_setup.sh`, `test_install.sh`, Dockerfiles, Makefiles and the ROCm version maps (`rocm_delta_releases.conf`, `rocm_kind_map.conf`). |
| `rocm/`, `comm/`, `tools/`, `extras/` | One directory per image layer. Each holds a Dockerfile plus the per-package setup scripts (`rocm/`, `comm/`, `tools/`, `extras/scripts/`). |
| `tutorials/` | Tutorial material. |
| `Examples.md` | Usage examples. |
| `QA/` | Small build and test checks used to validate parts of the install. |
| `infrastructure/AMI/` | Amazon Machine Image (AMI) build tree, with its own [README](infrastructure/AMI/README.md). |
| `managed_systems_status/` | Status notes for managed systems. |
| `cache.list`, `getpackages4cache.sh` | Package list and helper used for the local build cache described in [2.1.1](#211-building-the-four-images-of-the-container). |
| `figures/` | Flowcharts referenced below. |

## Prerequisites

Before you build or run anything, check the following:

- **Container path:** Docker or Podman installed. With Docker, your user is in the `docker` group and can run Docker commands without `sudo`. Podman is detected automatically, see [1.1](#11-podman-detection).
- **Disk space:** the images are large. The sample output in [2.1.2](#212-previewing-the-images) shows individual images in the 16 GB to 30 GB range, so plan for well over 100 GB across the four images plus the build scratch space.
- **GPU:** running a container with GPU access needs `/dev/kfd` and `/dev/dri` on the host, which come from the AMD GPU driver. Building does not require a GPU if you pass an explicit target architecture with `--amdgpu-gfxmodel`.
- **Bare metal path:** you must be able to run `sudo` on the target system.
- **Operating system:** see [1.4](#1.4-operating-system-info).

## 1. Synopsis

Two options are provided for testing an installation of AMD GPU software and frameworks:

1. Container installation, based on **Docker** or **Podman**. **Singularity** can also be used as explained in [1.2](#12-using-singularity-to-build-an-image). Jupyter-ready images can be built using the instructions in [1.3](#13-jupyter-ready-containers-with-rocm).
2. Bare metal installation.

### 1.1 Podman Detection

If Podman is installed instead of Docker, the scripts detect it and add the `--format docker` flag to the `docker build` commands. Detection is done in two ways depending on the script.

In `build-docker.sh`, the check looks for Podman emulating the Docker command line:

```
ADD_OPTIONS=""
PODMAN_DETECT=$(docker info 2>&1 | grep -i "emulate docker cli using podman" | wc -l)
if [[ "${PODMAN_DETECT}" -ge "1" ]]; then
   ADD_OPTIONS="${ADD_OPTIONS} --format docker"
fi
```

In `bare_system/test_install.sh`, the check selects between the `docker` and `podman` commands:

```
ADD_OPTIONS=""
echo "Using Docker as default, falling back to Podman if Docker is not installed"
if command docker -v >/dev/null 2>&1; then
    BUILDER=docker
elif command podman -v >/dev/null 2>&1; then
    BUILDER=podman
else
    echo "ERROR: neither Podman nor Docker found"
    exit 1
fi

if [[ "$BUILDER" == "podman" ]]; then
    ADD_OPTIONS="${ADD_OPTIONS} --format docker"
fi
```

### 1.2 Using Singularity to Build an Image

If Singularity is installed, you can create a Singularity image using the install scripts in this repo. First make a new directory from which the image will be built, and record its location:

```bash
mkdir singularity_dir
export SINGULARITY_DIR_PATH=$PWD
```

That directory needs enough free storage for the image. Then start a Singularity sandbox from a plain Docker image, for example Ubuntu 22.04:

```bash
singularity build --sandbox ${SINGULARITY_DIR_PATH}/singularity_dir docker://ubuntu:22.04
```

Install software into the directory:

```bash
singularity shell -e --writable --fakeroot -H $PWD:/home ${SINGULARITY_DIR_PATH}/singularity_dir
```

The flags matter here: `shell` lets you run scripts inside the sandbox, `--fakeroot` removes the need for `sudo`, `-e` clears host environment variables before entering the sandbox, and `-H` makes your current directory your home directory inside it.

**NOTE**: changes made to host directories while Singularity is running are visible on the host once you exit.

Once you are in, run `bare_system/main_setup.sh` with the options you need, as described in [2.2](#22-training-environment-install-on-bare-system).

Finally, build the image from the sandbox directory:

```bash
singularity build ${SINGULARITY_DIR_PATH}/singularity_image.sif ${SINGULARITY_DIR_PATH}/singularity_dir
```

This creates `singularity_image.sif` in `SINGULARITY_DIR_PATH`. To run it:

```bash
singularity run -e ${SINGULARITY_DIR_PATH}/singularity_image.sif
```

**NOTE**: as above, changes made inside the image to host directories that are mirrored into the image persist after you exit.

### 1.3 Jupyter-ready Containers with ROCm

You can use the scripts here to build a Jupyter-ready container with a ROCm installation. ROCm is AMD's open platform for GPU computing. The Dockerfile to use is [rocm/Dockerfile.jupyter](rocm/Dockerfile.jupyter).

The example below assumes you ssh from your local machine to a system where `podman` is installed, and then use Slurm (Simple Linux Utility for Resource Management) to get onto a compute node.

Log in and allocate a compute node, then note the node name:

```
hostname
```

From the compute node, after cloning this repo:

```
cd HPCTrainingDock/rocm

podman build --format docker -t jupyter_rocm -f Dockerfile.jupyter --progress=plain
```

Get the image ID:

```
podman images
```

The output should look similar to:

```
REPOSITORY                      TAG         IMAGE ID      CREATED            SIZE
localhost/jupyter_rocm          latest      78de89459679  About an hour ago  30.8 GB
```

Note the `IMAGE ID` and use it to run the container:

```
podman run -p 10000:8888 --device=/dev/kfd --device=/dev/dri --group-add=keep-groups --name jupyter_rocm --security-opt seccomp=unconfined IMAGE_ID
```

Note the token printed by the command, which looks something like:

```
   To access the server, open this file in a browser:
        file:///home/jovyan/.local/share/jupyter/runtime/jpserver-2-open.html
    Or copy and paste one of these URLs:
        http://localhost:8888/lab?token=5e2969809d46430439856d13c4c10e526ace832024024aac
        http://127.0.0.1:8888/lab?token=5e2969809d46430439856d13c4c10e526ace832024024aac
```

From your local system, open an ssh tunnel. The `-L` argument is `local_port:target_host:target_port`, where `target_host` is seen from the machine you ssh into:

```
ssh -L 10000:compute_node_name:10000 $USER@your.system.login.node
```

Replace `compute_node_name` with the name from `hostname`, and `your.system.login.node` with the login node you ssh into. Local port 10000 on your machine is forwarded to port 10000 on the compute node, where the container publishes it.

Then open this in your browser, with the token from above:

```
http://localhost:10000/lab?token=token_number
```

The Dockerfile can be extended to pull in more of the scripts in this repo and produce an image with a richer software stack than plain ROCm.

### 1.4 Operating System Info

The project focuses on Ubuntu. Some support is also available for Red Hat (Rocky Linux), SUSE and Debian, and that support is being extended. The distro you build for is selected with `--distro` and `--distro-version` in `build-docker.sh`, and with `--distro` in the `bare_system` scripts.

### 1.5 Supported Hardware

This is the list maintained by the project, not a guarantee. Data center GPUs are needed for multi-node scaling and for more GPU memory:

- Data center GPUs: `AMD Instinct MI300A, MI300X, MI250X, MI250, MI210, MI100, MI50, MI25`
- Workstation GPUs (usable single GPU performance): `AMD Radeon Pro W6800, V620, VII`
- Desktop GPUs (more limited memory): `AMD Radeon VII`

**NOTE**: GPUs not listed may work but have limited support. The [list of AMD GPU targets in the LLVM docs](https://llvm.org/docs/AMDGPUUsage.html#processors) can help you work out compiler support.

## 2. Model Installation Setup Instructions

Two setup options are provided: a container based on Docker or Podman, and a bare system install. The bare system install can be rehearsed in a container first.

### 2.1 Training Docker Container Build Steps

These instructions set up a container on `localhost` and assume:

1. Docker or Podman is installed.
2. For Docker, your userid is in the Docker group.
3. For Docker, you can run Docker commands without `sudo`.

#### 2.1.1 Building the Four Images of the Container

The build pulls a base OS image according to the `--distro` and `--distro-version` flags, then builds four images on top of it: `rocm`, `comm`, `tools` and `extras`. `comm` holds the Message Passing Interface (MPI) and collective communication libraries.

![container flowchart](figures/container_flowchart.png)

The ROCm version is given at build time with `--rocm-versions`. The examples below use 7.2.0. To see which ROCm versions the scripts know about, look at `bare_system/rocm_delta_releases.conf` and `bare_system/rocm_kind_map.conf`.

Several compilers and dependencies are built as part of the images. First clone this repo and go into it:

```bash
git clone https://github.com/awdemos/HPCTrainingDock.git
cd HPCTrainingDock
```

To build the four images:

```
./build-docker.sh --rocm-versions 7.2.0 --distro ubuntu --distro-version 24.04 --admin-username <admin> --admin-password <password>
```

`<admin>` defaults to `admin`, but the password must be given or the build script errors out. The default distribution is Ubuntu 24.04, so `--distro` and `--distro-version` can be omitted. To see all input flags:

```
./build-docker.sh --help
```

For more build output, add:

```bash
--output-verbosity
```

**NOTE**: the build script tries to detect the GPU on the machine it runs on. You can target a different GPU model with `--amdgpu-gfxmodel`, for example:

```bash
--amdgpu-gfxmodel=gfx90a
```

`gfx90a` and `gfx942` are AMD GPU target architecture names: `gfx90a` is the MI200 series and `gfx942` is the MI300 series. Passing this flag lets you build on a machine with no GPU at all, such as a laptop.

Building extra compilers takes a long time. Two flags shorten later builds by producing reusable compiler artifacts:

```bash
--build-gcc-latest
```

builds the latest version of `gcc` for offloading, and

```bash
--build-aomp-latest
```

builds the latest version of LLVM for offloading. Once built, these can be tarred up and placed in a cache directory:

```bash
CacheFiles/:
  ubuntu-24.04-rocm-7.2.0-gfx942
     aomp_18.0-1.tgz
      gcc-13.2.0.tgz
```

Then install from the cache with:

```bash
--use-cached-apps
```

This flag uses the prebuilt `gcc` and `aomp` found in `CacheFiles/${DISTRO}-${DISTRO_VERSION}-rocm-${ROCM_VERSION}`, as in the `ubuntu-24.04-rocm-7.2.0-gfx942` directory above. If you need to change what gets cached, `cache.list` and `getpackages4cache.sh` at the repo root are where that is handled.

#### 2.1.2 Previewing the Images

After a successful build:

```bash
docker images
```

Output similar to:

```bash
 REPOSITORY           TAG                                    IMAGE ID       CREATED          SIZE
 training             latest                                 fe63d37c10f4   40 minutes ago   27GB
 <admin>/tools       release-base-ubuntu-24.04-rocm-7.2.0   4ecc6b7a80f2   44 minutes ago   18.7GB
 <admin>/comm        release-base-ubuntu-24.04-rocm-7.2.0   37a84bef709a   47 minutes ago   16.1GB
 <admin>/rocm        release-base-ubuntu-24.04-rocm-7.2.0   bd8ca598d8a0   48 minutes ago   16.1GB
```

The `training` image is the combined image you run; the `<admin>/rocm`, `<admin>/comm` and `<admin>/tools` entries are the per-layer images tagged with the distro and ROCm version they were built for. Use the exact tag that `docker images` reports on your machine in the run command below.

You can also check the operating system inside a container with:

```bash
cat /etc/os-release
```

#### 2.1.3 Starting the Container

Start the container with the tag reported by `docker images`:

```bash
docker run -it --device=/dev/kfd --device=/dev/dri --group-add video -p 2222:22 --detach --name Training --rm -v $HOME/Class/training/hostdir:/hostdir --security-opt seccomp=unconfined training:latest
```

**NOTE**: on a machine with no GPU, such as a laptop, drop `--device=/dev/kfd` from the command.

Check running containers with `docker ps`.

#### 2.1.4 Accessing the Container

Wait a few seconds for the container to finish starting before you log in:

```bash
ssh <admin>@localhost -p 2222
```

Enter the `<password>` you set at build time. If you see:

```bash
kex_exchange_identification: read: Connection reset by peer
Connection reset by 127.0.0.1 port 2222
```

the container is still starting up; wait a little longer.

Once inside, you can start Slurm with the `manage.sh` script in the `bin` directory. To copy files from your local system into the container:

```bash
rsync -avz -e "ssh -p 2222" <file> <admin>@localhost:<path/to/destination>
```

#### 2.1.5 Enable VNC Server in Container

A graphical user interface (GUI) can be enabled in the container. There are two ways to reach it: through a tunnel to the node launching the container (**Method 1**), or through a tunnel directly to the container (**Method 2**). Method 2 is preferable when you do not have the information needed to reach the launching node. The instructions assume several ssh hops, as in this sample `.ssh/config` file on your local system:

```bash
Host Gateway
   HostName Gateway.<site>.com
   User <username> # on Gateway
   Port 22
   IdentityFile ~/.ssh/id_ed25519 # ssh key on local starting system
   ForwardX11 yes

Host Remoteserver
   ProxyJump Gateway
   HostName Remoteserver
   User <username> # on Remoteserver
   Port 22
   IdentityFile ~/.ssh/id_ed25519 # same ssh key file as above, on local system
   ForwardX11 yes

Host Container
   ProxyJump Remoteserver
   Hostname localhost
   Port 2222
   User <username> # on Container
   ForwardX11 yes
   StrictHostKeyChecking no
   IdentityFile ~/.ssh/id_ed25519 # same ssh key file as above, on local system
```

`Remoteserver` is the node launching the container. The setup is summarized in:

![ssh jumps](figures/ssh_jumps.png)

The figure assumes your local system is a Linux laptop or a Windows Subsystem for Linux (WSL) terminal. Steps 1, 2, 3, 7, 8, 9 and 10 are the same for both methods.

1. Build the container as in [2.1.1](#211-building-the-four-images-of-the-container), adding the flag `--build-x11vnc`.
2. Run the container as in [2.1.3](#213-starting-the-container), adding `-p 5950-5970:5900-5920` after `-p 2222:22`.
3. Access the container as in [2.1.4](#214-accessing-the-container).

**Method 1**

4. Access the node launching the container over ssh and copy the ssh public key from your local system into `.ssh/authorized_keys` on that node.
5. From the container, run `/usr/local/bin/startvnc.sh`. The relevant part of the output looks like:

```bash
or connect your VNC viewer to localhost:<port_number> with password <password>
```

Take note of the `<password>`.

6. To encrypt the traffic, pass the Virtual Network Computing (VNC) connection through an ssh tunnel. On your local system run:

```bash
ssh -L 5950:localhost:5950 -N -f <username>@Remoteserver
```

where `<username>` is the user you ssh into `Remoteserver` as.

**Method 2**

4. Access the container over ssh and copy the ssh public key from your local system into `.ssh/authorized_keys` in the container.
5. From the container, run `/usr/local/bin/startvnc.sh`. The relevant part of the output looks like:

```bash
or connect your VNC viewer to localhost:<port_number> with password <password>
```

Take note of the `<port_number>` and the `<password>`.

6. To encrypt the traffic, pass the VNC connection through an ssh tunnel. On your local system run:

```bash
ssh -L 5950:localhost:<port_number> -N -f <username>@Container
```

where `<username>` is the user you ssh into `Container` as, and `<port_number>` is the one from step 5.

**Both methods**

7. Install `remmina`:

```bash
sudo apt-get update
sudo apt-get install remmina
```

8. Launch it:

```bash
remmina &
```

9. In the Remmina GUI, click the icon in the top left corner (the one with the plus sign) and enter:

```bash
Protocol: Remmina VNC Plugin
Server: localhost:5950
Username: <username>
```

Then open the *Advanced* tab, check *Forget passwords after use*, click *Save and Connect*, and type the `<password>` from step 5. This opens the Remmina VNC window.

10. In the bottom left of the VNC window, click the terminal icon to get a terminal in the container. Desktop directories are added to your container home.

**Troubleshooting**

Test each ssh hop before opening the tunnel:

```bash
ssh Remoteserver
ssh Container
```

The tunnel persists until you destroy it. To list existing tunnels, search for *ssh* in the output of:

```bash
ps -ef
```

Then end one with:

```bash
kill <process_ID>
```

### 2.1.6 Killing the Container and Cleaning Up your System

To exit the container:

```bash
exit
```

The container keeps running in the background. To kill it:

```bash
docker kill Training
```

To clean up (**check that the only containers and images present are yours**):

```bash
docker rmi -f $(docker images -q)
docker system prune -a
```

### 2.2 Training Environment Install on Bare System

This section covers installing AMD GPU software directly on a system. It uses the same set of scripts as the container build, except that instead of being called from a Dockerfile they are called from a top level script that does not need Docker. One script, `test_install.sh`, does use a container, to test the bare system install before you deploy it.

To test the bare system install:

```bash
git clone https://github.com/awdemos/HPCTrainingDock.git && \
cd HPCTrainingDock && \
./bare_system/test_install.sh --rocm-version <rocm-version>
```

The Linux distro can also be set (default is Ubuntu 24.04). Some of the distros that have been tried:

```bash
--distro ubuntu
--distro rockylinux
--distro opensuse/leap
```

The command above clones the repo and runs `test_install.sh`, which in turn calls `main_setup.sh`, the script you would run for a real installation. `test_install.sh` builds a container, runs it automatically after the build, and lets you inspect it as `sysadmin`. Here is the flow:

![script flowchart](figures/script_flowchart.png)

Setting `--use-makefile 1` skips the scripted installation and puts you straight on the container, where packages can be installed with `make <package>` and tested with `make <package_tests>`. To see all input flags:

```
./bare_system/test_install.sh --help
```

When you are satisfied with the test install, run the real installation:

```bash
git clone --recursive https://github.com/awdemos/HPCTrainingDock.git && \
cd HPCTrainingDock && \
./bare_system/main_setup.sh --rocm-version <rocm-version> + other options
```

You need `sudo` on the target system for this to work. To see all input flags:

```
./bare_system/main_setup.sh --help
```

`main_setup.sh` calls a series of other scripts to install the software, passing them runtime flags that are not listed here. Packages are added over time, so the reliable way to see what will be installed is to open `main_setup.sh` and read it. Each of those scripts can also be run on its own to install a single package; they live in the `rocm`, `comm`, `tools` and `extras` directories.

**NOTE**: the scripts called by `main_setup.sh` are the same ones used by the containers, both the training container and the test container started by `test_install.sh`. They work on a bare system and inside a container because they run at the `sudo` level, and a container is already running as root, so no extra privilege handling is needed in either case.
