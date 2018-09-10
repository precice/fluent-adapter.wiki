**The following instructions only apply, if you are a TUM student or employee**

Currently available version 19.1, last tested version 18.2 on 10.9.2018.

1. To start working with the Fluent Adapter you need to get Fluent. It is available from the following [LRZ website](https://www.lrz.de/services/swbezug/lizenzen/ansys/ansys-teaching/).
2. For running Fluent on Linux PC using Centos 7 is recommended, since it has all necessary libraries. However, it also seems to be possible to get all the libraries for Ubuntu (https://www.cfd-online.com/Forums/ansys/199190-ansys-18-2-ubuntu-16-04-installation-guide.html).
3. Ansys Teaching products need a connection to a license server. Follow the instructions on the [LRZ website](https://www.lrz.de/services/swbezug/lizenzen/ansys/ansys-teaching/).

After the installation you have two programs installed: Fluent and ANSYS Workbench. Fluent is the CFD-solver and the workbench can be used for creating geometries, meshing and setting boundary conditions.

Fluent is started by running `$ ansys_inc/v182/fluent/bin/fluent` from a shell.
Workbench is started by running `$ ansys_inc/v182/Framework/bin/Linux64/runwb2`.

Consider adding the folders from above into your `.bashrc` to start fluent and the ANSYS workbench without having to type the full path. Fluent can also be started from the workbench GUI (Choose Fluid-Flow (Fluent), double-click on setup opens fluent).