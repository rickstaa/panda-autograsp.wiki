This page is used to display the most frequently used questions.


**Table of Contents**
- [Singularity questions](#Singularity-questions)
    - [Use ROS (python2) together with a conda python3 enviroment](#Use-ROS-(python2)-together-with-a-conda-python3-enviroment)
# Singularity questions

## Use ROS (python2) together with a conda python3 enviroment
As explained in [this topic](https://answers.ros.org/question/256886/conflict-anaconda-vs-ros-catking_pkg-not-found/) some problems exist when you are using ros inside a conda python3 environment. To ease the workflow I added some fixes inside the `.singularity_bashrc` file. Given these fixes when you want to work both with ROS and python3 scripts you have to remember the following:
- Activate the `tf-gpu` conda enviroment when you want to run and debug python3 scripts.
- Deactivate the `tf-gpu` conda enviroment when you want to launch ROS nodes.

