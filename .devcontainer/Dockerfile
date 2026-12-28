FROM ros:lyrical-ros-base

ARG USERNAME=devuser
ARG USER_UID=1001
ARG USER_GID=$USER_UID

# Install development tools
RUN apt-get update && apt-get install -y \
    sudo \
    build-essential \
    cmake \
    git \
    gdb \
    clang \
    clang-format \
    clang-tidy \
    python3-colcon-common-extensions \
    python3-rosdep \
    python3-vcstool \
    && rm -rf /var/lib/apt/lists/*

# Install ICU stuff.
RUN apt-get update \
    && apt-get install -y --no-install-recommends libicu-dev \
    && rm -rf /var/lib/apt/lists/*

# Create development user
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID \
               --gid $USER_GID \
               --create-home \
               --shell /bin/bash \
               $USERNAME

# Allow passwordless sudo
RUN echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" \
    > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

# Switch to development user
USER $USERNAME

WORKDIR /home/$USERNAME

# Configure ROS environment
RUN echo "source /opt/ros/lyrical/setup.bash" >> /home/$USERNAME/.bashrc