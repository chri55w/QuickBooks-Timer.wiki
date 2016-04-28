![image](https://cloud.githubusercontent.com/assets/10941226/14893278/a01a355a-0d66-11e6-96ac-e3b523886203.png)

## Overview
Import functionality for Employee / Customer Jobs / Service Items and Classes has been extracted from the local timer into this tool. The Manage Hidden Items control however is to allow filtering of QuickBooks Data from the timer itself. The Applications Import purpose and ideal interaction with the **QuickBooks Timer** is explained in the image below. 

![image](https://cloud.githubusercontent.com/assets/10941226/14108758/9b031b8a-f5b6-11e5-8d3c-9a27ba49aa84.png)

## Expected Use
When a new timer data file is exported from **QuickBooks Pro** the user exporting data should run this application so as to update the live database and then manage any items that should be hidden from the timers view.

## Process to Import Data
1. Clicking **`Load Data`** should populate the top grid with all data from the live database, then prompt the user to select an import file.
2. Selecting a file will import it into the application where it will be displayed in the lower grid.
3. The lower grid will only show the **NEW** or **CHANGED** records.
4. The user should check these files are correct then press `**Import File To Database**` this will insert / update effected records.
5. All data will be refreshed and no records should be shown in the lower grid.

### Video Demonstration
_`savsrv03/File-Savantech/QuickBooks Timer/Timer Data Import Tool/Videos/Basic Demonstration.mp4`_


## Process to Manage Hidden Items
1. To load the current items into the controls press the 'Refresh' button. this will fetch all items from the database and into the appropriate grids.
2. To hide items, select one or more items to hide from the Left (Visible Items) grid and press the right arrow button - located in the middle of the application window.
3. To show items, select one or more items to show from the Right (Hidden Items) grid and press the left arrow button - also located in the middle of the application window.


## Application Files
_`\\savsrv03\File-Savantech\QuickBooks Timer\Timer Data Import Tool\Application`_