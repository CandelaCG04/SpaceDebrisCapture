FROM osrf/ros:jazzy-desktop-full

ARG USERNAME=ros
ARG USER_UID=1000
ARG USER_GID=1000

# Non-root user matching your host UID, so files created in the container aren't owned by root
RUN userdel -r ubuntu 2>/dev/null || true \
 && groupadd --gid $USER_GID $USERNAME \
 && useradd -s /bin/bash --uid $USER_UID --gid $USER_GID -m $USERNAME \
 && apt-get update && apt-get install -y sudo \
 && echo "$USERNAME ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME \
 && chmod 0440 /etc/sudoers.d/$USERNAME

RUN apt-get update && apt-get install -y \
    ros-jazzy-ros-gz \
    ros-jazzy-xacro \
    ros-jazzy-ros2-control \
    ros-jazzy-ros2-controllers \
    ros-jazzy-gz-ros2-control \
    ros-jazzy-joint-state-publisher-gui \
    python3-colcon-common-extensions \
    git nano \
 && rm -rf /var/lib/apt/lists/*

USER $USERNAME
RUN rosdep update \
 && echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc \
 && echo '[ -f /ws/install/setup.bash ] && source /ws/install/setup.bash' >> ~/.bashrc

WORKDIR /ws