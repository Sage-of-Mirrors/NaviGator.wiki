<p align="center">
    <img src="https://github.com/Sage-of-Mirrors/NaviGator/assets/6289769/785fea07-e627-44a4-8884-66e9eb1b1685" width="1000" height="600" />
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
    1. [Lenny's Mod Loader (LML)](#lml)
        1. [traintracks.xml](#traintracksxml)
        2. [Track *.dat Files](#datfiles)
    2. [RedM](#redm)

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

NaviGator's Railroad Editor provides a a rough way to convert RDR1's railroad data into RDR2's format. Extract

```
redemption/territory_swall/swrailroad.rpf/swrailroad/swrailroad/swrailroad.wsi
```

from the Nintendo Switch version of Red Dead Redemption into a new folder; then, drag the `*.wsi` file onto the app window. This will output several `*.dat` files alongside a `traintracks.xml`. You may open this XML file like RDR2's native railroad data, but note the following:

* There are no junctions or stations defined in the RDR1 data, so the converted RDR2 data does not have them either; tracks will not automatically link together.
* The railroad points from RDR1 have been shifted to match their RDR2 counterparts. However, RDR2 lacks track sections that exist in RDR1, which would be the tracks in the Great Plains and Mexico. The tracks in these areas do not touch the ground or line up properly, so they must be modified manually to fit RDR2's version of the terrain.

## Importing into RDR2 <a name="importing"/>

Once you've made your railroad edits and saved them, you can import them into the game using either Lenny's Mod Loader (LML) or RedM.

### Lenny's Mod Loader (LML) <a name="lml"/>

While it is not required, it is suggested that mods updating the railroad should follow this folder structure:

```
mod_root
|--data
   |--traintracks.xml
   |--[base-game *.dat files being overridden]
|--stream
   |--[New *.dat files not in the base game]
```

`traintracks.xml` should go in `data/`, as should any <i>base-game</i> `*.dat` files being replaced. Any <i>new</i> `*.dat` files should be placed in `stream/`.

### traintracks.xml <a name="traintracksxml"/>

For the game to use any new `*.dat` files you create, you will need to include `traintracks.xml` as a `<FileReplacement>` element inside a `<Resource>` block:

```xml
<FileReplacement>
    <GamePath>common:/data/levels/rdr3/traintracks.xml</GamePath>
    <FilePath>data/traintracks.xml</FilePath>
</FileReplacement>
```

<b>Additionally</b>, you <i>must</i> change the filenames of the new `*.dat` files within `traintracks.xml` itself. By default, the `*.dat` filenames are output with the base game's paths, e.g. `common:/data/levels/rdr3/trains_old_west01.dat`. This should be modified to be `addonDLC:/[mod_name]/stream/[file_name].dat`, e.g.:

```xml
<train_track
    filename="addonDLC:/NaviGator/stream/greatplains_jnctw_rdr1.dat"
    trainConfigName="greatplains_jnctw_rdr1"
    stopsAtStations="true"
    brakingDist="10" />
```

### Track *.dat Files <a name="datfiles"/>

`*.dat` files being overridden from the base game can be replaced via the `<FileReplacement>` element:
```xml
<FileReplacement>
    <GamePath>common:/data/levels/rdr3/[file_name].dat</GamePath>
    <FilePath>data/[file_name].dat</FilePath>
</FileReplacement>
```

If you are adding any new `*.dat` files, you can simply add the `<StreamingFiles>` element to your `<Resource>`:

```xml
<StreamingFiles>stream</StreamingFiles>
```

### RedM <a name="redm"/>
todo