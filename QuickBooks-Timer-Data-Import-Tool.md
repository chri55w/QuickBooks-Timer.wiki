![image](https://cloud.githubusercontent.com/assets/10941226/14143090/40fb4c72-f681-11e5-8e2a-1142c78bdd02.png)

## Overview
Based on the application design changes to use a live database the use of importing **QuickBooks Timer** Data into each application risks changes in data across each application, Therefore Import functionality has been extracted to this tool. Its purpose and interaction with the **QuickBooks Timer** is explained in the image below

![image](https://cloud.githubusercontent.com/assets/10941226/14108758/9b031b8a-f5b6-11e5-8d3c-9a27ba49aa84.png)

## Expected Use
When a new timer data file is exported from **QuickBooks Pro** the user exporting data should run this application to update the live database.

## Process
1. Clicking **`Load Data`** should populate the top grid with all data from the live database, then prompt the user to select an import file.
2. Selecting a file will import it into the application where it will be displayed in the lower grid.
3. The lower grid will only show the **NEW** or **CHANGED** records.
4. The user should check these files are correct then press `**Import File To Database**` this will insert / update effected records.
5. All data will be refreshed and no records should be shown in the lower grid.

## Video Demonstration
_`savsrv03/File-Savantech/QuickBooks Timer/Timer Data Import Tool/Videos/Basic Demonstration.mp4`_


## Application Files
_`\\savsrv03\File-Savantech\QuickBooks Timer\Timer Data Import Tool\Application`_