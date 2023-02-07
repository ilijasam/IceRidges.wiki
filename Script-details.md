This page provides information and guidance on the codes, including details and instructions.

# S001_BeaufortGyreData_to_MatlabData

Transferring the raw data from [https://www2.whoi.edu/site/beaufortgyre/data/mooring-data/](https://www2.whoi.edu/site/beaufortgyre/data/mooring-data/) to MATLAB .mat files.

# S002_Rayleigh_criteria_example

This code is demonstrative example of how to use the RC.m function that is found in the [Supporting Files](https://github.com/ilijasam/IceRidges/tree/main/Supporting%20Files) folder.

RC.m function is used for example in S003 script for identifying the ridges.

# S003_ExtractWeeklyData

This scripts analyses ULS draft signal. Some details about how the script is working are given below.

1. The script is looping through season datasets as defined here:
```matlab
% defining which years to be analysed for 4 different locations A, B, C, D
loc_yrs{1} = [03:08 10:15 16 17];
loc_yrs{2} = [03 04 06 08 10 12 13 15 16 17];
loc_yrs{3} = [03 04 05 07];
loc_yrs{4} = [06 07 08 10 12 13 14 16 17];
```
For example ```loc_yrs{4} = [14]``` finds the dataset **uls14d_draft.mat** in the folder that is defined here:

```matlab
MatFilesFolder = 'c:\Users\ilijas\OneDrive - NTNU\PhD\IceRidges\MAT files';
```

2. Data files stored in ```MatFilesFolder``` have naming format `uls + two digits for year + letter for location (a,b,c,d) + _draft.mat` . The code, particularly the looping portion, must be redone if a different format for the data files is utilized.

3. Data is divided into weeks (given that variable ```level_ice_statistics_days = 7;```).

4. Each week becomes a data point with the following variables extracted:

```matlab
    LI_DM = [];         %   level ice estimate
    LI_AM = [];         %   level ice estimate DEEPEST MODE
    D = [];             %   deepest keel estimate
    N = [];             %   number of ridges
    M = [];             %   mean keel depth
    T = [];             %   mean time in the week's subsample
    WS = [];            %   week start timing
    WE = [];            %   week end timing
    D_all = [];         %   collection of all of the keels
    T_all = [];         %   collection of all the times
    Year = [];          %   year of the specific datapoint (week)
    Location = [];      %   location of the specific datapoint (week)
    Dmax = [];          %   maximum deel depth
    PKSall = [];        %   all of the distribution's peaks values
    LOCSall = [];       %   all of the distribution's peaks locations
```

5. There are two methods for calculating level ice thickness depending on whether `estimate_hourly = 1;` is set to 1 or 0.  In Samardžija & Høyland (2023), the method defined in `estimate_hourly = 1;` is used.

* If the following variable is set to `estimate_hourly = 1;` 
For each week level ice thickness is estimated by finding the absolute mode LI_AM and the deepest mode LI_DM method (see figure below for an example on how these modes were calculated for draft signal with one day length). The process starts by finding the thickness estimates for 3-hour intervals (```level_ice_time = 3;```) and then creating a probability density function for the thickness estimates of the whole week (```level_ice_statistics_days = 7;```) based on the 3-hour intervals.

![image](https://user-images.githubusercontent.com/124308255/216758825-56ea8b77-f8ad-4613-926f-b3b8a3a32b0b.png)


* If the following variable is set to `estimate_hourly = 0;` 
The step of fist estimating hourly LI thickness is skipped. Draft PDF is made directly on  ULS draft signal.

6. ```D = [];             %   deepest keel estimate``` is calculated by making an exponential distribution of the week's ridges and probabilistically determining what would be the expected deepest keel given the distribution and the number of present ridges. This variable is not used directly in Samardžija & Høyland (2023).

7. This section is crucial as it outlines the parameters for determining the deepest mode. The parameters specified dictate that modes deeper than 3 meters will be disregarded, and modes with a vertical axis value less than 0.25 will also be disregarded in order to eliminate erroneous modes that may occur.

The influence of threshold imposed in `pks>0.25` can be analyzed in S008_MaxModeThresholdAnalysis.

```matlab
                [pks,locs] = findpeaks(f,xi);                           % intensities and locations of all modes
                if not(isempty(max(locs(   (locs<3)&(pks>0.25)    ))))
                    DM(n) = max(locs(   (locs<3)&(pks>0.25)    ));      % finding the deepest mode estimate
                else
                    DM(n) = 0;
                    to_keep(n) = 0;
                end
```

8. It is important to acknowledge that the automated procedure for determining level ice thickness (modes) is not flawless and may result in some inaccuracies. To mitigate this, it is necessary to conduct a manual review of the results and make any necessary corrections. This manual review is performed in a subsequent script.

# S004_ResultsVisualAnalysis

This script is used for visual observation of the results obtained from S003. The script loops through the week. User can navigate through a season's results using NumPad as instructed below.

```matlab
% Instructions for looping through the weeks
%     - run the script
%     - NumPad1 for going one week back
%     - NumPad2 for going one week forward
%     - Esc for stopping the loop
```

# S005_ResultsManualCorrection
To ensure the accuracy of your results, it is important to review the data points generated by the S003 process. While the procedure for obtaining these results is automated, it is not perfect and errors may occur. To address these errors, you will need to manually correct or remove any flawed data that is present.

This script makes it possible to loop through all data points and provides visual aids to assist you in your review. Once you run the script, several figures will be generated that can help you understand the data better. You can easily navigate through the data points by using the following commands:

```matlab

% INSTRUCTIONS FOR GOING THROUGH THE LOOP
% 
%     - Arrow right     -   Go one week forward
%     - Arrow left      -   Go one week back
%     - Arrow up        -   Go 5 weeks forward
%     - Arrow down      -   Go 5 weeks back
%     - NumPad 0        -   Select the point to be analysed in Figure 4 (only horisontal location is enogh)
%     - Enter           -   Correct the location of level ice thickness in Figure 3
%     - NumPad -        -   Delete current point
%     - Esc             -   Go forward to next season/location

% In order to close the loop completely do the following
%       First press "NumPad +" and then press "Esc"
```

You have the option to load previous manual corrections and make additions or modifications to them:

```matlab
load('Results\results1')                    % !!! LOAD RESULTS FROM S003
load('Results\ManualCorrection_3.mat')      % !!! LOAD PREVIOUS MANUAL CORRECTION RESULTS (IF AVAILABLE)
```

# S006_PreliminaryAnalysisAndSimulation

This code generates multiple figures utilized in the initial analysis phase. Additionally, it conducts some preliminary simulations.

