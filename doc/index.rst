rqt_srv
=======

``rqt_srv`` shows the fields of the request and of the response of ROS 2 service types, like ``turtlesim_msgs/srv/Spawn``.
It is an `rqt <https://docs.ros.org/en/rolling/p/rqt/>`_ plugin: it runs in its own window, or inside ``rqt`` next to other plugins.

It shows service *types*, from the installed packages: no node needs to run.
To call a running service, use ``rqt_service_caller``, or ``ros2 service call``.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-srv
   $ ros2 run rqt_srv rqt_srv

.. image:: images/spawn.png
   :alt: rqt_srv showing the request and the response of turtlesim_msgs/srv/Spawn
   :width: 600

Follow :doc:`tutorials` to look at the service type of turtlesim's ``/spawn``, then call it.

.. toctree::
   :maxdepth: 2

   self
   tutorials
   Package information </standards>

1. Running it
-------------

* ``ros2 run rqt_srv rqt_srv`` opens ``rqt_srv`` in its own window.
* ``rqt -s rqt_srv`` does the same, from ``rqt``.
* ``rqt`` opens ``rqt``: add ``rqt_srv`` from ``Plugins > Services > Service Type Browser``.

``rqt_srv`` has no command line options, and doesn't save any setting: it starts empty each time.

2. Showing a service type
-------------------------

* In the first list, choose a package. It only lists the installed packages that define services.
* In the second list, choose a service of this package.
* Click ``+``.

Two rows are added at the bottom of the tree: ``Service Request`` and ``Service Response``.
Click the arrow before a row to see its fields. For each field:

* ``Tree`` is its name;
* ``Type`` is its type, like ``float``, ``string``, ``type_description_interfaces/TypeDescription``,
  or ``sequence<rcl_interfaces/Parameter>`` for an array;
* ``Path`` is the type of the service, followed by the names of the fields that lead to it.

A field whose type is a message can be expanded too, to see its own fields.
Arrays (``sequence<...>``) can't be expanded.
A service without fields, like ``std_srvs/srv/Empty``, has a request and a response with no arrow.

The lists can be searched by typing: click a list, press ``Esc`` to close it, and type the start of a name.

Each click on ``+`` adds the service again, even if it is already in the tree.

3. The right click menu
-----------------------

Click a row, then right click it:

* ``View Text`` opens a window with the definition, like in the ``.srv`` or ``.msg`` file, but without comments,
  and with the Python names of the types, like ``float`` for ``float32``:

  * on ``Service Request`` or ``Service Response``: the whole service, the request and the response separated by ``---``;
  * on a field whose type is a message: the fields of this message;
  * on a field of a basic type, like ``float``: just the name of the type.

  ``View Text`` doesn't work on arrays (see :ref:`Known issues`).

* ``Remove message`` removes the selected row from the tree.
  Select a ``Service Request`` or ``Service Response`` row: each one is removed on its own.
  With a field selected, another row is removed (see :ref:`Known issues`).

.. image:: images/view_text.png
   :alt: The View Text window, with the definition of turtlesim_msgs/srv/Spawn
   :width: 450

``ros2 interface show`` prints the original definition on the command line, with its comments and types:

.. code-block:: console

   $ ros2 interface show turtlesim_msgs/srv/Spawn

.. _Known issues:

4. Known issues
---------------

* ``View Text`` on an array field, like ``parameters`` of ``rcl_interfaces/srv/SetParametersAtomically``, opens nothing,
  and prints ``ModuleNotFoundError: No module named 'sequence<rcl_interfaces'`` in the terminal.
* ``Remove message`` with a field selected doesn't remove this field, nor its service: it removes the top level row with the same position.
  For example, with the first field of the second service selected, the first row of the tree is removed.
* Removing a service takes two steps: ``Service Request`` and ``Service Response`` are removed one at a time.
