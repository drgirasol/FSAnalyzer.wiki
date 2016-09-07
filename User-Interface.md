[HOME](https://github.com/drgirasol/FSAnalyzer/wiki)
![](https://lh3.googleusercontent.com/XpcxWyDvfLfj7XTlzVzU77fg3HTPGPhOMruc2tSFXueRyS_dHlK0mOKTPJgevIYaaHEvE-gVGR9nTrs=w956-h967-rw)

## Features
1. Settings
     * "[M]" - For Marker, changes display of data to the marker dye channel
     * "[D]" - For Dye, changes display of data to the by the pulldown menu defined dye channel
     * "Selected dye channel" - Pulldown menu, names are extracted from read data
     * "Minimum threshold" - Here the user can define the threshold that shall be applied to dye channels
     * "Ignore approximately first X bases" - Here the user can define how many bp shall be ignored in analysis
2. Figure Options
     * Allows the user to open and close *.fig files to view their contents
3. Dataset Options
     * Allows to save or load a previously saved dataset, dataintegrity is checked by MD5 hash
4. Status Box
     * Shows all status messages the FSAnalyzer outputs
5. Progress Bar
     * Shows the status of the current calculation
6. Data Management In- and Output
     * "Select Data" opens a dialogue where the user is asked to select a folder, if this folder contains a minimum of 2 *.fsa files, a SizeStandard*.txt and SampleIDs*.txt file, these will be automatically loaded as experiment, if none of these are found the user is asked to locate them, optionally if no or more than one save file (*.mat) is detected the user can define a save to be immediately loaded without preanalysis of data. While only one save file is present, this will be automatically loaded (also dataintegrity is checked by MD5 hash)
     * "Graphics" starts the plotting and saving of all loaded files data to *.fig (editable) and *.jpg (static) files as pictures
     * "Analysis" starts the Analysis defined in the data selection process
      * TBP
      * SSR
     * "Graphics and Analysis" Starts a combined execution of previously mentioned "Graphics" and "Analysis"
7. Switch files
     * Arrowbuttons allow to switch between data of all loaded files
8. Manual correction of data
     * "Correct" - TOGGLE - Allows do disable or enable detected peaks. (Detected peaks are marked with a red circle)
     * "Select" - TOGGLE - Allows to manually define peaks in loaded data
9. Current File indicator
     * Shows the name and index of file shown at the moment as the number of files
10. Graphic manipulation tools
     * "Move" - TOGGLE - Rightclick into plotwindow, while holding move the mouse to move data
     * "Zoom in" - TOGGLE - Rightclick to zoom in, hold and drag rectangle to zoom in selection, doubleclick to zoom to default
     * "Zoom out" - TOGGLE - Rightclick to zoom out, doubleclick to zoom to default
     * "Select Point" - TOGGLE - Rightclick on datacurve (blue) to show coordinates of selected point

## Guide

## Troubleshooting