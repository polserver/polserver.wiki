## eScript Module Definition
eScript Modules are files used by the compiler to translate the eScript language functions to the POL Core's internal functions. The files are broken up and sorted by generally common functionalities or topics.
The files are commonly stored within the Scripts/Modules folder and locations are referenced in the ecompile.cfg file by the `ModuleDirectory` setting.

## Availble eScript Modules
* Attribute
* Basic
* BasicIO
* Boat
* CfgFile
* CliLoc
* [DataFile](../Datafile-Module)
* File
* Guild
* Http
* Math
* Npc
* OS
* Party
* PolSys
* Storage
* MySQL
* Unicode
* UO
* Util
* Vitals

## Accessing a module
From within a script or include file you can access a particular module by calling the `use` expression for example to load the vitals module you would type `use vitals;`, common practice is to store all of the used modules at the top of the script or include.