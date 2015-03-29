Welcome to the QDriller wiki!

This is just going to be where i try and dump some of the more broadscale ideas as i have them. The basic idea behind the project is to create a QGIS plugin that has the ability to handle and display drillhole data, initially in plan view, and hopefully also in sections

---

#Basic Structure#

##GUI structure##
i envision the gui consisting of three parts; the "Project screen", the "Plan View" and "Section View". the Project and Plan may be incorporated into the one dialog box as the Plan view will probably only have a few elements. The Section view will almost certainly need its own dialog box.

###Project Screen###
Functionality to include:
-choose all the data files
-load/save a "project" ie the settings for a set of data so that they can be reaccessed at a later date (this may involve/include some variation on the way QGIS project files work)
-display basic information about the project (number of holes etc

###Plan View###
Functionality to include:
-creation of attributed log shapefiles from downhole data text files
-creation of generic drill traces and annotation type files (labels, dowhnhole ticks etc)

###Section View###
Functionality to include:
-embedded mapcanvas and layer list for displaying sections
-the ability to have multiple tabs/be able to move through sections easily?

---

##Behind the Scenes##
There are a few basic things that need to be able to be done:
-read data from simple text files
-draw drill traces using collar location and downhole survey (orientation) data
-be able to spatially represent (ie log) downhole data such as lithology, assays

Other useful things include
-labels along the trace to denote downhole depth
-linegraphs or histogram representation of downhole data

---

##Data Structure##
