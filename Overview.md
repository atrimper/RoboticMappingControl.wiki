Overall Goal: 
    Build robot to map environment and draw map on PC. Then control the robot via a C# GUI.

Project Task List:
    Measure distance to nearby obstacles
    Send data to the C# GUI on the PC
    Plot distances on C# GUI
    User chooses path for robot in GUI
    Path data is sent back to robot
    Robot moves along path

C# GUI:
    The C# GUI code base is centered around Form1.cs, a class which defines the main form of the GUI. This form includes 3 pushbuttons and a map, which is the central interaction point of the GUI. The buttons are utilized in their "clicked" event, and start the send/receive data sequences, and clear the path that the user has drawn. 

    The map's main function is to show the distance measurements that the robot has sent to the GUI. Each angle, from 0 to 360 degrees, has an associated distance (centimeters), which is plotted as a point on the map. These points are stored in a list of tuples, where each tuple is an angle-distance pair (angle, distance). The user, now having the map to base his/her path choice on, can click on the map, adding waypoints for the robot to pass through. These waypoints are stored in a LinkedList of distance-angle points (measured in pixels), where the first element in the LinkedList is the center of the map. By walking the LinkedList and performing a little bit of trigonometry, a LinkedList of (distance, angle) Tuples is generated, representing the relative angle (degrees) and distance (centimeters) that the robot must move from each point to the next. All distances are relative to the max map size, which is defined in Defines.cs. The map can easily be changed in size and scale by changing the static variables in Defines.cs.

C++ Control Code:
    For information on the C++ code that controls robot motion and serial communication from the robot side, see the mbed wiki page referenced in the repository description.

