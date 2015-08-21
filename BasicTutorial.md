# The ForSyDe-Eclipse Basic Tutorial
The goal of this tutorial is to introduce the main components and capabilities of the ForSyDe-Eclipse project.

## Installation and Setup
ForSyDe is a software development platform which can be extended with plug-ins and features.
The standard way of distributing such extensions is via update sites.
However, as ForSyDe-Eclipse is still under development, the user needs to open the plug-in projects in Eclipse and run a new instance of Eclipse from the base Eclipse in order to have an environment with all new plug-ins available.

1. Make sure you have [downloaded](https://eclipse.org/downloads/) and installed Eclipse.
It is suggested to use the *Eclipse Modeling Tools* bundle.
At the time of writing this tutorial, the Eclipse version with which ForSyDe-Eclipse is developed and tested is Mars (4.5.0).
On Linux systems it is not recommended to install Eclipse from the repository as upgrading and extending it might break it.
Instead you can download the Eclipse bundle and unzip it in your Home folder.

2. Once you have the Eclipse modeling tools up and running, you need to install the required components used by ForSyDe-Eclipse from the [Eclipse Marketplace](https://marketplace.eclipse.org/).
You can do that via *Help->Install Modeling Components* or *Help->Eclipse Marketplace...* and searching the solution you are interested in.
Make sure you have the following installed:
 - EcoreTools
 - ATL
 - Sirius
 - Acceleo

 3. Clone/Check-out the ForSyDe-Eclipse repository.
You will end up with such a directory structure:
```
.
├── ForSyDe-ATL
├── misc
└── plugins
    ├── se.kth.ict.forsyde
    ├── se.kth.ict.forsyde.codegen.forsydesystemc
    ├── se.kth.ict.forsyde.codegen.forsydesystemc.ui
    ├── se.kth.ict.forsyde.design
    ├── se.kth.ict.forsyde.edit
    └── se.kth.ict.forsyde.editor
```
The `plugins` folder contains the projects which need to be imported into the base Eclipse application instance.

4. Import all plug-in projects into the workspace of the base Eclipse instance by:
 - *File->Import...* to open the import dialog
 - select *General->Existing Projects into Workspace* within th import dialog and hitting *Next >*
 - hit *Browse...* next to the *Select root directory* and choose the `plugins` folder.
 - make sure *Search for nested projects* is checked on and all plug-in projects are selected for import before hitting *Finish*.
