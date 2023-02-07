This page contains the description of miscellaneous parts of scripts.

***
# FigureScripts

This folder contains scripts for making figures from [Samardžija & Høyland (2023)](https://doi.org/10.1016/j.oceaneng.2022.113593).


# Supporting Files folder

This folder contains mostly external scripts found on [MATLAB File Exchange](https://se.mathworks.com/matlabcentral/fileexchange/) and some of house-made scripts. 

# epp.m

This function creates an exceedence probability plot (e.g., red points in the figure below).

![image](https://user-images.githubusercontent.com/124308255/216913005-5bdbc07b-fc04-48a7-b493-811fcf236103.png)


# MATLAB Toolboxes

To use the scripts, the following toolboxes must be installed and available for use:

* Signal Processing Toolbox
* Statistics and Machine Learning Toolbox
* Mapping Toolbox
* Image Processing Toolbox

# MAT files folder

In several scripts, you will be asked to specify the location where the .mat files containing the ULS draft data are stored. This location can be specified in the following manner:

Example code: 
```matlab 
MatFilesFolder = 'c:\Users\ilijas\OneDrive - NTNU\PhD\IceRidges\MAT files';
``` 

You can create these .mat files by using S001 and the ULS draft data available at [https://www2.whoi.edu/site/beaufortgyre/data/mooring-data/](https://www2.whoi.edu/site/beaufortgyre/data/mooring-data/)




# RC data - folder

This folder contains data with identified ridges (draft and time of occurrence).

# Figure locations

The location of figures is working well with double screen with 2560x1440 resolution. If this is not the case for the user, the figure locations should be adjusted (typical part of code where this can be done is shown below).

Most of the scripts use ```office_screens```  variable to switch to double screen placement of figures.

```matlab
            if office_screens==1
                set(gcf,'Position',[3286.00        600.00        350.00        240.00])
            else
                set(gcf,'Position',[630 530 300 240])
            end
```

# myfig(a,b) 

This function opens a figure with predefined settings, aimed to eliminate the repetitive definition of settings for each figure.

a - Figure number

b - Clear figure?

Code:

```matlab
%% This function loads my personal preferences for MATLAB FIGURES
% Created by: IS, 02.03.2023

function fig = myfig(num,c)
pause(0.1)
    fig = figure(num);
    if c == 1
        clf
    end
    set(gcf,'color','w')
    hold on
    grid on
    box on
end
```
