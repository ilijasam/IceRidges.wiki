##### RC data - folder

This folder containes data with identified ridges (draft and time of occurance).

##### Figure locations

The location of figures is working well with double screen with 2560x1440 resolution. If this is not the case for the user, the figure locations should be adjusted (typical part of code where this can be done is shown below).

Most of the scripts use ```matlab office_screens```  variable to switch to double screen placement of figures.

```matlab
            if office_screens==1
                set(gcf,'Position',[3286.00        600.00        350.00        240.00])
            else
                set(gcf,'Position',[630 530 300 240])
            end
```

