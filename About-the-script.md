## About The Script (tracking.py)
V 1.0 (July 2015)
This script was written for Andreas Papadopulos of Fred Meunier's lab to automate calculations for particle tracking data exported from Metamorph.

### INPUT: 
The input is a CSV file (comma delimited) with the following headers (must be exact words but any order):
 'TRACK NUMBER', 'frame number', 'x', 'y', 'intensity'

### SCRIPT PROCESSING:
1. For each track, each coordinate is compared with the previous coordinate and the delta-x (dx), delta-y (dy) calculated.
1. X and Y values are then rounded as per the specified "Decimal places" 
1. Rounded X,Y pairs are then averaged across the whole data set for dx, dy, intensity, frame number
1. Polar co-ordinates are calculated from the dx, dy values
1. Quiver plots are created for each Track as well as a combined plot of all processed Tracks
1. A subset of plots can be determined by 'Number of Plots' From and To values where 0 is the first plot

### OUTPUT:
1. **Data file**: a CSV file is generated after processing with the following headers:
 'Track', 'Frame','x','y','roundx', 'roundy', 'dx', 'dy','rho', 'theta', 'intensity','framecount'
1. **Plots**: Each track is individually plotted to a PNG file in the specified "Output Files Folder". 
**Total plots** can be created by selecting either Matlab or Plotly.  
* The **Matlab** plot can be altered and saved in various formats but will need to be closed to complete or continue (unfortunately, python threads don't work well with matplotlib on Windows).
* The **plotly** plot will launch a browser window but must first be initialised with the account details.  Either setup own account or you can use the QBI software account.  See [https://plot.ly/python/getting-started/](https://plot.ly/python/getting-started/) for details.

Any issues or suggestions - please contact Liz Cooper-Williams, QBI (e.cooperwilliams@uq.edu.au)