# SpaceDebrisCapture

Simulation of an autonomous orbital debris removal system: a chaser spacecraft with a deployable (origami-folded) robotic arm and a bucket end effector that captures ~10 cm debris in low Earth orbit.

**Stack:** ROS 2 Jazzy + Gazebo Harmonic

There are two ways to set up your environment:

| Option | When to use it |
|---|---|
| **A. Docker (recommended)** | Everyone gets an identical environment. Works on any Linux distro and on Windows 11 via WSL2. |
| **B. Native install** | You're on Ubuntu 24.04 (or a distro based on it, like Linux Mint 22) and prefer to install ROS directly. |

You only need one of them.

---

## Option A: Docker (recommended)

### A1. Install Docker (once)

On Ubuntu 24.04 or Linux Mint 22:

```bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$UBUNTU_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Allow your user to run Docker without `sudo`:

```bash
sudo usermod -aG docker $USER
```

> **Important:** log out and log back in (or reboot) after this step. Until you do, `docker` commands fail with `permission denied ... docker.sock`.

Check that it works (no `sudo`):

```bash
docker run hello-world
```

On other distros, follow the [official Docker install guide](https://docs.docker.com/engine/install/). On Windows 11, install Docker Desktop with the WSL2 backend and run all commands below inside your WSL2 Ubuntu terminal.

### A2. Clone the repo

```bash
git clone <repo-url>
cd SpaceDebrisCapture
```

### A3. Build and start the container

```bash
xhost +local:                  # allow the container to open windows (repeat after every reboot)
docker compose build           # first time only; downloads a few GB
docker compose up -d           # start the container in the background
docker compose exec dev bash   # open a shell inside the container
```

You can run `docker compose exec dev bash` in as many terminals as you need.

### A4. Verify

Inside the container:

```bash
echo $ROS_DISTRO      # should print: jazzy
gz sim shapes.sdf     # a Gazebo window with a few shapes should open
```

### A5. Daily use

- The repo folder is shared with the container at `/ws`. Edit code on your laptop with any editor; changes appear inside the container immediately.
- Run `colcon build` and all ROS/Gazebo commands **inside** the container.
- When you're done: `docker compose down`.
- If someone changes the `Dockerfile`, rebuild with `docker compose build`.

**VS Code users:** install the *Dev Containers* extension, open the repo folder and choose **Reopen in Container**. VS Code then runs inside the container and you can skip A3 (you still need `xhost +local:` for Gazebo windows).

---

## Option B: Native install

Prerequisites: Ubuntu 24.04 (Noble), or a distro based on it such as Linux Mint 22.

### B1. Add the ROS package repository

```bash
sudo apt update && sudo apt install -y curl

export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')

curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"

sudo dpkg -i /tmp/ros2-apt-source.deb
```

### B2. Install ROS 2, Gazebo and the development tools

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ros-jazzy-desktop ros-jazzy-ros-gz ros-dev-tools
```

Gazebo Harmonic comes with `ros-jazzy-ros-gz`. Do not install Gazebo separately.

### B3. Load ROS automatically in each terminal

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### B4. Set up rosdep

`rosdep` installs the system dependencies of your ROS packages.

```bash
sudo rosdep init
rosdep update
```

> **Note:** on a distro based on Ubuntu (e.g. Linux Mint), rosdep may not recognize your system. Add this to `~/.bashrc` to make it treat your system as Ubuntu 24.04:
>
> ```bash
> export ROS_OS_OVERRIDE=ubuntu:24.04:noble
> ```

### B5. Verify

```bash
echo $ROS_DISTRO      # should print: jazzy
gz sim shapes.sdf     # a Gazebo window with a few shapes should open
```

---

## Building the workspace

The repo root is the colcon workspace; packages live in `src/`. From the repo root (`/ws` in Docker):

```bash
rosdep install --from-paths src --ignore-src -y   # install package dependencies
colcon build --symlink-install
source install/setup.bash
```

`build/`, `install/` and `log/` are generated and ignored by git.

## Repository structure

```
SpaceDebrisCapture/
├── .devcontainer/        # Docker environment (Dockerfile, VS Code config)
├── docker-compose.yml
├── src/                  # ROS 2 packages
└── README.md
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `permission denied ... docker.sock` | You haven't logged out and back in since `usermod -aG docker`. Run `groups` to check that `docker` is listed. |
| `cannot open display` / Gazebo window doesn't appear | Run `xhost +local:` on the host (outside the container), then try again. |
| Gazebo window is black, very slow or crashes | Usually the graphics driver. On NVIDIA, install the recommended proprietary driver (Mint: *Driver Manager*) and ask the team about GPU support in Docker. |
| Files in the repo are owned by root | Your user ID isn't 1000 (check with `id -u`). Set `USER_UID` and `USER_GID` in `.devcontainer/Dockerfile` to your IDs and rebuild. |