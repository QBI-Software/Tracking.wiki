# Instructions for Use
V 1.1 (Sep 2015)
This script was written for Andreas Papadopulos of Prof Fred Meunier's lab (QBI) to automate calculations for particle tracking data exported from Metamorph.

##INPUT: 
1. The input is a CSV file (comma delimited) with the following headers (must be exact words but any order):  'TRACK NUMBER', 'frame number', 'x', 'y', 'intensity'  OR
2. Input from CSV or Metamorph .trc file directly (no headers) - ensure columns are in the following order: 
[0] 'TRACK NUMBER'
[1] 'frame number'
[2] 'x',
[3] 'y'
[5] 'intensity'

##SCRIPT PROCESSING:
1. For each track, each coordinate is compared with the previous coordinate and the delta-x (dx), delta-y (dy) calculated.
2. X and Y values are then rounded as per the specified "Decimal (avg)" 
3. Rounded X,Y pairs are then averaged across the whole data set for dx, dy, intensity, frame number
4. Polar co-ordinates are calculated from the dx, dy values

##OUTPUT:
###Data files: 
1. A CSV file is generated in the "Output Files Folder" with the name specified in "Output Filename" after processing with the following headers:
'Track', 'Frame','x','y','roundx', 'roundy', 'dx', 'dy','rho', 'theta', 'intensity','framecount'
2. Individual CSV files will also be generated for ROI data with filenames "ROI_x-y.csv" (x,y coords of the first point in the polygon)

###Quiver Plots: 
Quiver plots may be created as a combined plot of all processed Tracks.  The quiver plots are strongly influenced by the rounding of the x,y coordinates as configured with "Decimal (avg)" as all particles are included.

####RANGE: 
Choose "All Tracks" OR a subset of tracks to be plotted by entering "From" and "To" values where 1 is the first plot

####DISPLAY: 
  1. If "**Save as PNG**" is checked, each track in the range is individually plotted to a PNG file in the specified "Output Files Folder". 
  2. If "**Total Plot (avg)**" is checked, a single Matlab plot is generated plotting the tracks in the range specified
  3. If "**Contours**" is set to more than 0 (100 is recommended), contour lines will be drawn on the total quiver plot (ie 0 is off)
  4. The arrow size for the quiver plots can be set (0.2 is default) but < 0.1 is better for large datasets

####TRACKS:
  Some basic filters can be set for the original data.  These are displayed per track in the review window and can be set with limits (the units are relative to the coordinates):
  1. Minimum number of points in a track
  2. Minimum and maximum length of a track.  The tracklength is the full path length for each track.

###Total Quiver Plot (avg)
The Total Plot  is a Matlab interactive quiver plot of averaged tracks which supports standard functions such as save and print as well as toggle buttons for zoom,  cursor information, etc.  
####ROIs:
In addition, some region of interest (ROI) functionality has been added: 
   1. A pencil tool allows an ROI to be drawn around points. This is a toggle tool and is active as soon as the plot appears.  The tracks with particles appearing within the ROI coordinates are included in the selection. Clicking away will clear the selection.
   2. A graph tool will save the ROI data to a CSV file and also produce a heatmap with contours. (Note the heatmap is a radial interpolation of the rho data, representing particle speed)

####REVIEW TRACKS (this is available once the initial data processing is run)
Each track within the specified range and filters is displayed as:
  1. XY plot and
  2. CSD/MSD plot over time (Coefficient of diffusion).  The type can be chosen from the "**Displacement**" choice of Cumulative Square Displacement (CSD) or Mean Square Displacement (MSD).
Scroll through each plot number with the up/down arrows or type in a number within the range.  A track can be excluded by selecting the "**Exclude**" checkbox.
  3. Other datasets can be loaded for review by clicking on "**Load dataset**".  This must be in the format of the output files (main output, ROI or saved plot data).
  4. Click on "**Save Plot data**"  to save the reviewed track data to a file except those marked for exclusion.  The filename default convention is <name>_<min_number_points>_<min_tracklength>_<max_tracklength> but this is completely optional.

####CLEAR
To completely restart, click on "**Clear**", which should reinitialize the application.


###USER SETTINGS:
A user configuration file should be saved in your home directory as ".trackerconfig.ini"

SOURCE CODE:
The Public repository for the source code is at https://github.com/QBI-Software/Tracking

Any issues or suggestions - please contact Liz Cooper-Williams, QBI (e.cooperwilliams@uq.edu.au)