Welcome to the QDriller wiki!

This is just going to be where i try and dump some of the more broadscale ideas as i have them. The basic idea behind the project is to create a QGIS plugin that has the ability to handle and display drillhole data, initially in plan view, and hopefully also in sections

---

#Basic Structure#

##GUI structure##
I envision the GUI consisting of three parts; the "Project screen", the "Plan View" and "Section View". the Project and Plan may be incorporated into the one dialog box as the Plan view will probably only have a few elements. The Section view will almost certainly need its own dialog box.

###Project Screen###
Functionality to include:
- choose all the data files
- load/save a "project" ie the settings for a set of data so that they can be reaccessed at a later date (this may involve/include some variation on the way QGIS project files work)
- display basic information about the project (number of holes etc

###Plan View###
Functionality to include:
- creation of attributed log shapefiles from downhole data text files
- creation of generic drill traces and annotation type files (labels, dowhnhole ticks etc)

###Section View###
Functionality to include:
- embedded mapcanvas and layer list for displaying sections
- the ability to have multiple tabs/be able to move through sections easily?

---

##Behind the Scenes##
There are a few basic things that need to be able to be done:
- read data from simple text files
- draw drill traces using collar location and downhole survey (orientation) data
- be able to spatially represent (ie log) downhole data such as lithology, assays

Other useful things include
- labels along the trace to denote downhole depth
- linegraphs or histogram representation of downhole data

---

##Data Structure##
The input data is simple to allow for wide compatibility. Drillhole data will be held in delimited text files (early work is with csv files), but will follow a format widely used throughout the industry:
- **Collar File** a text file with one entry for each drillhole in the set, with its Easting, Northing Elevation (RL) and end of hole depth(EOH). This defines the location of the beginning of the  drillhole and the maximum depth drilled.*HoleID, Easting, Northing, EOH*
- **Survey File** a text file with the downhole orientation survey data, with dip and azimuth data at periodic downhole depths. Holes without downhole survey data will still need this file, but will only have one entry (at the collar) of the initial setup orientation. *HoleID, Downhole depth, Dip, Azimuth*
- **Data Files** text files that form the meat of the datasets. These can be many a varied, a can include any data which is defined by a downhole interval, such as assay data, geological logs, petrophysical measurements etc. The structure is rigid for the first three fields (HoleID, Downhole From, Dowhnhole To), and followed by any number of data columns *HoleID, From, To, Data1....DataN*

---

##Code Structure##
**qdriller.py** the core implentation/interface with QGIS. Largely left as is from the Plugin Builder. May be altered at a later point to setup menus etc

**qdriller_dialog.py** Code for the actions triggered in the GUI and the support code for the GUI. 

**qdriller_utilities.py** The real engine room. Where all the technical coding is stored to do all the calculations and useful functions that are the purpose of the plugin. These methods will be called from the *qdriller_dialog.py* code