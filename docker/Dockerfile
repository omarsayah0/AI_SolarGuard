# Use the official ROS 2 image as the base image
FROM ros:jazzy

# Set environment variables 
# first line is for non-interactive apt operations, second line specifies the ROS distribution
# and the second line is for sourcing the ROS setup script when a new shell is opened
ENV DEBIAN_FRONTEND=noninteractive
ENV ROS_DISTRO=jazzy

# Install necessary packages for ROS 2 development, including the desktop version of ROS 2, ROS 2 Gazebo integration, colcon build tools, and some utilities like git and nano. After installing the packages, clean up the apt cache to reduce the image size.
RUN apt update && apt install -y \
    ros-jazzy-desktop \
    ros-jazzy-ros-gz \
    python3-colcon-common-extensions \
    python3-pip \
    git \
    nano \
    && rm -rf /var/lib/apt/lists/*

# Create a workspace directory for ROS 2 development
WORKDIR /workspace

# Source the ROS 2 setup script to ensure that ROS 2 commands are available in the terminal. This line appends the command to source the ROS 2 setup script to the .bashrc file, so it will be executed every time a new shell is opened.
RUN echo "source /opt/ros/jazzy/setup.bash" >> /root/.bashrc