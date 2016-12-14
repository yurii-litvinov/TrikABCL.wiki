This document was written in anticipation that you have installed [trikSDK](https://github.com/trikset/trikRuntime/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%80%D0%B0%D0%B1%D0%BE%D1%87%D0%B5%D0%B3%D0%BE-%D0%BE%D0%BA%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F#%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-sdk) using default path `/opt/trik-sdk`. If some other path was chosen, use it instead of default path throughout the document.

First of all, before creating custom nodes you should read [Beginner Level tutorials](http://wiki.ros.org/ROS/Tutorials) from Core ROS Tutorials. We support catkin building tool in the project.

Then, open /opt/ros/indigo/share/ros/rostoolchain.cmake (create this file if it doesn`t exist) and replace it`s content with following lines:

    set(CMAKE_CROSSCOMPILING true)
    set(CMAKE_SYSTEM_NAME Linux)
    set(CMAKE_C_COMPILER /opt/trik-sdk/sysroots/i686-oesdk-linux/usr/bin/arm-oe-linux-gnueabi/arm-oe-linux-gnueabi-gcc)
    set(CMAKE_CXX_COMPILER /opt/trik-sdk/sysroots/i686-oesdk-linux/usr/bin/arm-oe-linux-gnueabi/arm-oe-linux-gnueabi-g++)
    set(CMAKE_FIND_ROOT_PATH /opt/trik-sdk/sysroots/i686-oesdk-linux/usr/bin /opt/trik-sdk/sysroots/i686-oesdk-linux/usr/bin/arm-oe-linux-gnueabi $PATH)
    set(CMAKE_FIND_ROOT_PATH /opt/trik-sdk/sysroots/arm926ejste-oe-linux-gnueabi)
    set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM BOTH)
    set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
    set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
    set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
    set(CMAKE_PREFIX_PATH /opt/trik-sdk/sysroots/arm926ejste-oe-linux-gnueabi/opt/ros/indigo /opt/ros/indigo)
    set(PYTHON_EXECUTABLE /usr/bin/python)
    set(LD_LIBRARY_PATH /opt/trik-sdk/sysroots/arm926ejste-oe-linux-gnueabi/opt/ros/indigo/lib)
    set(ROS_PACKAGE_PATH /opt/trik-sdk/sysroots/arm926ejste-oe-linux-gnueabi/opt/ros/indigo/share)
    set(PATH /opt/trik-sdk/sysroots/arm926ejste-oe-linux-gnueabi/opt/ros/indigo/bin:${PATH})

Next, as cross commpiler looks for libraries in /home/builder/trik-distro/build/tmp-eglibc/sysroots/trikboard, you should create following nested folders and link two folders by these commands:

    mkdir -p /home/builder/trik-distro/build/tmp-eglibc/sysroots
    ln -s /opt/trik-sdk/sysroots/arm926ejste-oe-linux-gnueabi /home/builder/trik-distro/build/tmp-eglibc/sysroots/trikboard

To build a node for TRIK you need to use following command being in a project directory:
`catkin_make -DCMAKE_TOOLCHAIN_FILE=/opt/ros/indigo/share/ros/rostoolchain.cmake`

Example of ROS nodes working on TRIK is located on ros_node_example branch. Once you have cloned this branch, place ros_node_example folder at <your_path_to_trikRuntime>/trikRuntime/tests/ so the project could link with trikRuntime libs. TrikRuntime should be [built for ARM](https://github.com/trikset/trikRuntime/wiki/%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0-trikRuntime).

The project contains "talker" and "listener" nodes from Beginner Level tutorials adapted for TRIK. "Talker" node runs on TRIK. It continuosly reads data from specified in talker.cpp encoder ("E4" by default) and publish it on a topic. "Listener" node runs on a PC or TRIK. It continuosly reads published information from this topic.
