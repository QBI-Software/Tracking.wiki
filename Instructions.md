# Instructions for Use

V 2.2 (Oct 2015)
This script was written for members of Prof Fred Meunier's lab (QBI) to automate calculations for particle tracking data exported from Metamorph.

## INPUT: 

1. The input is a CSV file (comma delimited) with the following headers (must be exact words but any order):  `'TRACK NUMBER', 'frame number', 'x', 'y', 'intensity'`  OR
2. Input from CSV or Metamorph .trc file directly (no headers) - ensure columns are in the following order: 
    * `[0] 'TRACK NUMBER'`
    * `[1] 'frame number'`
    * `[2] 'x',`
    * `[3] 'y'`
    * `[5] 'intensity'`

## SCRIPT PROCESSING:

The tracking data expects two-dimensional coordinates (XY) over sequential frames.
1. For each track, the XY displacement per frame is calculated (as delta-x (dx), delta-y (dy)).
2. Polar co-ordinates are calculated as velocity from the dx, dy values (as rho (speed) and theta (direction))
3. To determine average velocities at each position, specify the number of decimal places at "Decimal (avg)"  - if greater than 2, it is unlikely to have any averaging, otherwise, all data is averaged at these positions.
4. Tracking data can be filtered by number of points or total displacement (end - start).
5. Mean squared displacement (MSD) is calculated for each track over linearly increasing timeframes with reference to the initial position.
 

## OUTPUT:

**Data files:** 

1.    A CSV file is generated in the "Output Files Folder" with the name specified in "Output Filename" after processing with the following headers (where sd=square displacement):
`'Track', 'Frame','x','y','roundx', 'roundy', 'dx', 'dy','rho', 'theta', 'intensity','framecount','sd'`
2.     Individual CSV files can be generated for ROI data with filenames "ROI_x-y.csv" (x,y coords of the first point in the polygon)

**Quiver Plots:** 
Quiver plots are created from the polar coordinates where the length and direction represents the averaged speed of particle/s at that xy position over a single frame interval.  The number of particles averaged (independent of track) depends on the rounding of the x,y coordinates as configured with "Decimal (for avg)".

    1. RANGE: Choose "All Tracks" OR a subset of tracks to be plotted by entering "From" and "To" values where 1 is the first plot
    2. DISPLAY: 
        a. If "Individual PNG plots" is checked, each track in the range is saved to a PNG file in the specified "Output Files Folder". 
        b. If "Total Plot" is checked, a single Matlab plot is generated plotting the tracks in the range specified (further details below).
        c. If "Contours" is set to more than 0 (100 is recommended), contour lines will be drawn on the total quiver plot (ie 0 is off).
        d. The arrow size for the quiver plots can be set (0.2 is default) but < 0.1 is better for large datasets.
    3. TRACKS: Tracks from the original data can be filtered before processing (ie, before clicking "Run") by: 
      a. Minimum number of points in a track
      b. Minimum and maximum length of a track.  The tracklength is the total displacement for each track.

The **Total Plot** is an interactive quiver plot of all tracks in the specified range.  The plot supports standard functions such as save and print as well as toggle buttons for zoom,  cursor information, etc.  In addition, some region of interest (ROI) functionality has been added: 

    a. A pencil tool allows an ROI to be drawn around points. This is a toggle tool as is the zoom tool.  The tracks with particles appearing within the ROI coordinates are included in the selection. Clicking away will clear the selection.
    b. A graph tool will save the ROI data to a CSV file and also produce a heatmap with contours. (Note the heatmap is a radial interpolation of the rho data, representing particle speed)

### REVIEW TRACKS

(this is available once the initial data processing has run)
Scroll through each plot number with the up/down arrows (or up/down keys on keyboard) or type in a number within the range.  A track can be excluded by selecting the "Exclude" checkbox. Each track is displayed as:
    
    a. XY plot and
    b. Mean Square Displacement (MSD) plot over time intervals.  
The MSD is calculated as the mean distance travelled by a particle in the track over 1D,2D,3D,4D, etc, time intervals where D represents the distance travelled between successive frames.  The equation is given by:
 `MSD = mean(((xd - x0)^2 + (yd-y0)^2))  / (td - t0))` for d=1, d=2, d=3 etc for each xy coordinate position.

Other datasets can be loaded for review by clicking on "Load dataset".  This must be in the format of the output data files (as above).

Click on "Save plot data"  to save the reviewed track data and the MSD data to csv files except those marked for exclusion.  
 - The filename default convention is `<total_PLOTS>_<min_number_points>_<min_tracklength>_<max_tracklength>[_msd]`  
 - The saved plots will be reloaded.

### CLEAR

To completely restart, click on "Clear", which should reinitialize the application.

### USER SETTINGS:

A user configuration file should be saved in your home directory as ".trackerconfig.ini"

### SOURCE CODE:

The Public repository for the source code is at https://github.com/QBI-Software/Tracking

Any issues or suggestions - please contact Liz Cooper-Williams, QBI (e.cooperwilliams@uq.edu.au)

*******************************************************************************
_Copyright (C) 2015  QBI Software, The University of Queensland_

_This program is free software; you can redistribute it and/or modify_
_it under the terms of the GNU General Public License as published by_
_the Free Software Foundation; either version 2 of the License, or_
_(at your option) any later version._

_This program is distributed in the hope that it will be useful,_
_but WITHOUT ANY WARRANTY; without even the implied warranty of_
_MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the_
_GNU General Public License for more details._