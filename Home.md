# *Migration guide ROS1->ROS2*
**Author : Damien GAUTIER**  
**Date : 08/18/2023**  
## Content
This guide is intended for a migration where a significant part of the source code will remain identical or at least similar. 
There is already sufficient [documentation](/wiki/Documentation) for ROS2 and for ROS1. Plus, there are tutorials with codes that cover all the main features.  
But, when porting to ROS2, I felt lost with all this information. I spent most of my time searching for the equivalent piece of code in ROS2.  
That's why, the idea behind this repository is to highlight and store the main pieces of code. There will also be notes/comments for each feature about things I have come across and found interesting to discuss.

*In the following sections, links to more in-depth analyses are included. I recommend to browse them to have a better understanding of the related notions.*  
## TL;DR : ROS1 vs ROS2
ROS2 keeps the paradigm for main features like [subscribers](/wiki/Subscriber), [publishers](/wiki/Publisher), [services](/wiki/Services), [parameters](/wiki/Parameters), actions, [tfs](/wiki/Transform), [launchfiles](/wiki/Launchfile), [nodes](/wiki/Node), [bags](/wiki/Bags), [interface generation](/wiki/Interface%20definition) and [nodelets](/wiki/Nodelets%20(ROS1)%20and%20Components%20(ROS2)). The only ones that have undergone significant changes are :  
- [services](/wiki/Services) : they are now asynchronous (need to take a look at [ROS scheduling](/wiki/Executors))   
- [parameters](/wiki/Parameters) : each node handles its own parameters (can be handled, cf. [my library](https://git.ct2mc.cmdl.pro/KARTOSAMPLER/ros2_client_server_global_parameter_lib))    
- actions : services are used for goal and result (have not been studied)   

Code interfaces are quite the same. You just have to adapt to some stricter rules (for example, interface headers now have a /msg,  /srv or /action prefix and are written in snake_case).  

Likewise, [compilation](/wiki/terminal%20commands) and [package/workspace architecture](/wiki/Workspace%20and%20package%20architecture) keep the same idea, with a few changes. But, the main differences lie at the very heart of ROS. ROS2 now relies on DDS, which changes the architecture of ROS layers. Therefore a migration can be literal but when there is a mix of ROS communications, it is needed to have a look at how [ROS2 schedules everything](/wiki/Executors). ROS1 scheduled things by FIFO whereas ROS2 has a more deterministic way : everything is handled at the 'same' level.  
ROS1 performances can be achieved by ROS2, but DDS and QoS must be configured. Overall, ROS2 aims to be more deterministic, robust and reliable. Therefore,the migration to ROS2 is mainly aimed at strengthening the code and being up to date with linux/ros distros (i.e. ROS1 EOL in 2025). The difficulties of doing this increase with the number of ROS communications mixed in a node.   

# Other guides
Check the page [documentation](/wiki/Documentation).

# Prerequisites
1. Understanding the overall concepts of ROS    
2. Some knowledge of OOP(Object Oriented Programming) in C++ and Python  
3. Check global architectural differences : [short explanation](https://medium.com/schmiedeone/getting-started-with-ros2-part-1-d4c3b7335c71) || [long explanation](https://www.youtube.com/watch?v=yn638LmVwlw)  
4. OPTIONAL BUT HIGHLY RECOMMENDED IF CODE HAS SEVERAL ROS communications in one node : [ROS Scheduling : ROS1 vs ROS2](/wiki/Executors)

You can refer to the [Documentation](/wiki/Documentation) for resources.  

# Guidelines for migrating
### 0. Plan for migrating

The plan is as follows : [this one](https://roboticsbackend.com/migrate-ros-project-from-ros1-to-ros2/). The idea is to migrate packages/nodes one by one. If we want to test ROS2 packages, we may need those from ROS1. The link between them can be made through the ros1_bridge, see the [Intercommunication between ros1 and ros2 (ros1_bridge)](/wiki/Intercommunication%20between%20ros1%20and%20ros2) page. The bridge acts as an intermediary and degrades performance. The idea is to make as few links as possible to reduce this degradation. Therefore, it can be interesting to migrate notion by notion, especially when ros1_bridge doesn't manage action.
There are also some automation tools, check the corresponding page [here](/wiki/Automation%20tools). I don't recommend them, as they are too generic.  

Before starting migrating, it is needed to configure the computer, check the corresponding page : [Configure your computer for ROS1 and or ROS2 on Ubuntu 20.04](/wiki/Configure%20your%20computer%20for%20ROS1%20and%20or%20ROS2%20on%20Ubuntu%2020.04).  

*The following instructions are for migrating a package.*  

### 1. Isolate the package with all the files you want to migrate and understand the general principle  
To do this you can consult the main launchfile and identify the executable. Then, you can use the package and visualize it on rqt. The [terminal commands](/wiki/terminal%20commands) page stores the main differences for terminal commands.  

### 2. List all the dependencies 
List all the dependencies of ROS1 and find their equivalent in ROS2 : Are there any changes ? Are they important ?  
You can refer to the [excel sheet](../../src/branch/main/doc/liste_des_dependances.ods) that stores some changes.  
 
### 3. Modify the package and workspace architecture
ROS2 hasn't the same package and workspace architecture, check the corresponding page : [Workspace and package architecture](Workspace%20and%20package%20architecture).  
### 4. Modify 'others files'
You can change them right away, but I recommend to start bothering about them once you meet them in the source code.   

1. Modify CMakeLists.txt and package.xml for the main features, you will update it progressively during the migration:  
	- [Pure C++ package : package.xml and CMakeLists.txt](/wiki/Pure%20C++%20package%20:%20package.xml%20and%20CMakeLists.txt)  
    - [Pure Python package : package.xml and setup.py](/wiki/Pure%20Python%20package%20:%20package.xml%20and%20setup.py)  
    - [both python and cpp nodes](https://roboticsbackend.com/ros2-package-for-both-python-and-cpp-nodes/)  

2. Update yaml files :  
	- [Parameters YAML files migration guide](https://docs.ros.org/en/humble/How-To-Guides/Parameters-YAML-files-migration-guide.html)  
    
3. Update launchfile :  
	- [Launch file migration](/wiki/Launchfile)  
    
4. Update the interface generation (msg/srv/action) :  
	- [Interface generation](Interface%20definition)  

### 5. Modify source code
To modify the source code you can migrate step by step. At each step, compile until there are no more errors. The compiler is now ament, if you want to know the differences between catkin, check [ament vs catkin](https://design.ros2.org/articles/ament.html). For terminal commands, check [here](/wiki/terminal%20commands).  

0. Check the ros client library documentation whenever you need :  
	- [rclcpp](https://docs.ros2.org/latest/api/rclcpp/)  
	- [rclpy](https://docs.ros2.org/latest/api/rclpy/)  
 
1. Identify what depends on ROS and what does not.

2. Change the Node architecture :
	- [Node](/wiki/Node)  

3. Change Parameters declaration :  
	- [Parameters](/wiki/Parameters)  

4. Change ROS communication :  
	- [Publisher](/wiki/Publisher) 
	- [Subscriber](/wiki/Subscriber)   
	- [Services](/wiki/Services)  
 
 Each snippet of codes works with the Node architecture defined in 2..
 If there is a mix of ROS communication BE CAREFUL about ROS SCHEDULING, more information on the corresponding page : [Executors](/wiki/Executors).  

5. Other notions :  
	- [tf](/wiki/Transform)  
	- [Nodelets](/wiki/Nodelets%20(ROS1)%20and%20Components%20(ROS2))  
    - [ConstPtr](https://answers.ros.org/question/212857/what-is-constptr/) deprecated => [ConstSharedPtr](https://docs.ros2.org/crystal/rclcpp_cpp_client_library_overview.html#advanced-messages-and-allocators)  

### 6. Test the package
Now, we need to test the package. You can stimulate it with inputs and get the outputs. Compare them to the desired behavior and adjust the code. Repeat this until you get the desired behavior.  
One way to stimulate your package is by replaying a bag. If you want to replay/convert a ros1 bag into a ros2 bag you can take a look [here](/wiki/Bags).

### Optional : Improve it with new notions
1. To manage a node as a state machine : [Lifecycle](/wiki/Lifecycle%20Node)