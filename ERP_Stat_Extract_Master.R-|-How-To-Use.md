**Purpose**

This wiki page explains how to use the ERP_Stat_Extract_Master.R script. This script was generously written by Dr. Peter Clayson. The purpose of this script is to extract ERP amplitude and latency values from single subject text files. The single subject text files come from Dr. Joe Dien's ERP toolkit. You will have multiple text files for each subject, with each trial type having a different text file. In order to get these text files you will need to average, transform, and edit your ept file. Then, you can press the "save" button, and uncheck combined averages to save individual level text files. See the EP Toolkit documentation for greater detail. 

As a note, there is a specific format the all of the text files need to be named in. If there are extra "_", spaces, or other extra characters the script will not work. For example, ADCombo_rb_101_Correct.txt, ADCombo_rb2118___Error.txt, or CA_Cont_210_cC.txt are okay but ADCombo_rb2118___Error_.txt is not okay. Additionally, you need to remove any files that have "sub" (towards the end) or "evt" in the name. These are extra files that are not needed. 

**Variables to Change**
After opening the script in R Studio, there are a couple of variables you need to change before the script will work. 

`save.user.wd <- "~/Desktop/text_files/"` is the working directory where all of the single subject text files are located. ONLY text files are allowed in this folder.

`save.path <- "~/Desktop/Intensity_Pe_values_01012020.csv"` is the directory and file name where you want your results saved. It must be a csv.

`which.chan<- "54,55,61,62,78,79"              ##Channels in ROI (NO spaces, SEPARATE by commas)` These are the electrodes you want to extract data from. This will take the mean across electrodes, rather than each electrode separately. 

`epoch.begin.seg<- -400     ##Beginning of segment (e.g., -400; should ALWAYS be negative)` This is the beginning of your epoch window, as you defined in NetStation. This number should **always** be negative.

`epoch.end.seg<- 800           ##End of segment (e.g., 800; should ALWAYS be positive)` This is the end of your epoch window, as you defined in NetStation. This number should **always** be positive. 

`startwin.ms<- 200              ##Begining of Adaptive Mean Window in ms` This is the beginning of your window of interest for the adaptive mean, meaning where you would like to pull your ERP values from. This should **always** be positive. 

`endwin.ms<- 400            ##End of Adaptive Mean Window in ms` This is the end of your window of interest for the adaptive mean.

`start.meanwin.ms<- 200       ##Begining of Mean amplitude window in ms` This is the beginning of your window for interest for the mean amplitude. 

`end.meanwin.ms<- 400         ##End of Mean amplitude windown in ms` This is the end of your window of interest for the mean amplitude.

`size.adp.ms<- 16              ##How many ms before/after to average around peak` This is the number of milliseconds before and after the peak amplitude which will be averaged over to get the adaptive mean. 

`samp.rate <- 250              ##Sampling rate in Hz (e.g., 250, 500, or 1000)` This is the sampling rate of your data. _Usually_ this will be 250 Hz but there are situations where it will need to be changed.

`which.peak <- "pos"           ##Extract for negative peak (neg) or positive peak (pos)` Is your peak of interest positive (i.e., for the P3 or Pe) or is it negative (i.e., ERN or N2)?

Once you have filled out all of these variables, you should be able to run the entire script. In the console window it will print out an example of the data frame it created, along with printing the csv to the path you defined above. If you are seeing -999 in your console window after the script has been run **the script has failed.** Possible reasons for failure include that the data is not in the path you specified, or more likely, the naming convention if your text files is wrong. If the script is still failing after checking these two things, feel free to reach out and ask someone for help.

Your csv file will reiterate where the data came from and your window of interest at the top. Then, it will list your participants and have mean amplitude, peak amplitude, adaptive mean amplitude, centroid amplitude, and a latency measure. You can now use these values in your statistical analyses.