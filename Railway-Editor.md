<p align="center">
    <img src="https://github.com/Sage-of-Mirrors/NaviGator/assets/6289769/4ceb7955-188f-4174-9f6a-d6a6b9f7ff2b" width="600" height="400" />
</p>

The <b>Railway Editor</b> allows you to add, remove, and edit the paths that trains can travel along. This does not include the visuals, e.g. track models and bridges; those must be added separately.

## Table of Contents
1. [Setup](#setup)
2. [Usage](#usage)
    1. [Overview](#overview)
    2. [The Viewport](#viewport)
    3. [Data Editors](#data-editors)
    4. [Extra: Converting RDR1's Railroad](#rdr1-railroad)
3. [Importing into RDR2](#importing)

## Setup <a name="setup"/>
The Railroad Editor operates on individual files that must be extracted from `common_0.rpf`. This can be accomplished with any RPF tool that can extract files decrypted and uncompressed.

Extract the following files into a new folder:
```
common:/data/levels/rdr3/trains2.dat
common:/data/levels/rdr3/trains1.dat
common:/data/levels/rdr3/freight_nb1_inter.dat
common:/data/levels/rdr3/minecart_Jam3_4.dat
common:/data/levels/rdr3/trolley1.dat
common:/data/levels/rdr3/trolley2.dat
common:/data/levels/rdr3/rivers1.dat
common:/data/levels/rdr3/trains3.dat
common:/data/levels/rdr3/trains_intersection1_3.dat
common:/data/levels/rdr3/trains_intersection1_ann.dat
common:/data/levels/rdr3/trains_intersection1_app.dat
common:/data/levels/rdr3/trains_intersection2_3.dat
common:/data/levels/rdr3/trains_intersection2_ann.dat
common:/data/levels/rdr3/trains_intersection3_cor.dat
common:/data/levels/rdr3/trains_nb1.dat
common:/data/levels/rdr3/trains_nb2.dat
common:/data/levels/rdr3/trains_nb3.dat
common:/data/levels/rdr3/trains_old_west01.dat
common:/data/levels/rdr3/trains_old_west02.dat
common:/data/levels/rdr3/trains_old_west03.dat
common:/data/levels/rdr3/trains_old_west_intersection01.dat
common:/data/levels/rdr3/trains_old_west_intersection02.dat
common:/data/levels/rdr3/trains_rob3.dat
common:/data/levels/rdr3/trolley3.dat
common:/data/levels/rdr3/trolley4.dat
common:/data/levels/rdr3/trolley_intersection2.dat
common:/data/levels/rdr3/trolley_intersection3.dat
common:/data/levels/rdr3/trolley_intersection5.dat
common:/data/levels/rdr3/traintracks.xml
```
Note that the `*.dat` files and `traintracks.xml` <i>must</i> be placed in the same folder together.

When that's done, you can load the railroad data by either dragging `traintracks.xml` onto the app window, or opening the XML file via `File -> Open`. If any of the `*.dat` files are missing, a popup will open to warn you; if this happens, ensure that you have extracted all of the required files and try opening the XML file again.
## Usage <a name="usage"/>
### Overview <a name="overview"></a>
todo
### The Viewport<a name="viewport"></a>
todo
### Data Editors<a name="data-editors"></a>
todo
### Extra: Converting RDR1's Railroad <a name="rdr1-railroad"></a>
NaviGator's Railroad Editor provides a a rough way to convert RDR1's railroad data into RDR2's format. Extract `[TODO]/swrailroad.wsi` from the Nintendo Switch version of Red Dead Redemption into a new folder; then, drag the `*.wsi` file onto the app window. This will output several `*.dat` files alongside a `traintracks.xml`. You may open this XML file like RDR2's native railroad data, but note the following:
* There are no junctions or stations defined in the RDR1 data, so the converted RDR2 data does not have them either; tracks will not automatically link together.
* The railroad points from RDR1 have been shifted to match their RDR2 counterparts. However, the sections that RDR2 lacks, the Great Plains and Mexico, do not touch the ground in many places. These tracks must be modified manually to fit RDR2's version of the terrain.
## Importing into RDR2 <a name="importing"/>
todo