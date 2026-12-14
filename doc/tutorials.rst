Tutorial
========

`turtlesim <https://docs.ros.org/en/rolling/p/turtlesim/>`_ has a service ``/spawn`` that adds a turtle.
This tutorial finds its type, looks at its request and response with ``rqt_srv``, then calls it.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-srv ros-rolling-turtlesim

Open a new terminal for each command that keeps running, and source ROS 2 in each one.

1. Find the type of the service
-------------------------------

Start turtlesim:

.. code-block:: console

   $ ros2 run turtlesim turtlesim_node

Ask for the type of ``/spawn``:

.. code-block:: console

   $ ros2 service type /spawn
   turtlesim_msgs/srv/Spawn

2. Show the service type
------------------------

.. code-block:: console

   $ ros2 run rqt_srv rqt_srv

* In the first list, choose ``turtlesim_msgs``.
* In the second list, choose ``Spawn``.
* Click ``+``.

The tree has two new rows, ``Service Request`` and ``Service Response``.
Click the arrows before them:

.. image:: images/spawn.png
   :alt: rqt_srv showing the request and the response of turtlesim_msgs/srv/Spawn
   :width: 600

The request has the position ``x`` and ``y`` of the new turtle, its orientation ``theta``, and its ``name``.
The response has a ``name``: the name of the turtle that was added.

3. View the definition
----------------------

Click ``Service Request``, then right click it, and choose ``View Text``.
A window shows the definition of the service:

.. code-block:: text

   float x
   float y
   float theta
   string name
   ---
   string name

The request is above ``---``, and the response below it. Close the window with ``Close``.
``ros2 interface show turtlesim_msgs/srv/Spawn`` prints the original file, with ``float32`` and its comments.

4. Call the service
-------------------

With the fields of the request, call ``/spawn``:

.. code-block:: console

   $ ros2 service call /spawn turtlesim_msgs/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.0, name: turtle2}"
   requester: making request: turtlesim_msgs.srv.Spawn_Request(x=2.0, y=2.0, theta=0.0, name='turtle2')

   response:
   turtlesim_msgs.srv.Spawn_Response(name='turtle2')

A second turtle appears in turtlesim, and the response has its name, as ``rqt_srv`` showed.

5. Clean the tree
-----------------

Right click ``Service Request`` and choose ``Remove message``: its ``Service Response`` is removed with it,
and the tree is empty again.
