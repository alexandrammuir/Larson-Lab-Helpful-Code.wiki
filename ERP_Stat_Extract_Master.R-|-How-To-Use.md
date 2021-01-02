**Purpose**

This wiki page explains how to use the ERP_Stat_Extract_Master.R script. This script was generously written by Dr. Peter Clayson. The purpose of this script is to extract ERP amplitude and latency values from single subject text files. The single subject text files come from Dr. Joe Dien's ERP toolkit. You will have multiple text files for each subject, with each trial type having a different text file. In order to get these text files you will need to average, transform, and edit your ept file. Then, you can press the "save" button, and uncheck combined averages to save individual level text files. See the EP Toolkit documentation for greater detail. 

As a note, there is a specific format the all of the text files need to be named in. If there are extra "_", spaces, or other extra characters the script will not work. For example, ADCombo_rb_101_Correct.txt, ADCombo_rb2118___Error.txt, or CA_Cont_210_cC.txt are okay but ADCombo_rb2118___Error_.txt is not okay. Additionally, you need to remove any files that have "sub" (towards the end) or "evt" in the name. These are extra files that are not needed. 

**Variables to Change**
After opening the script in R Studio, there are a couple of variables you need to change before the script will work. 

`save.user.wd <- "~/Desktop/text_files/"` is the working directory where all of the single subject text files are located. ONLY text files are allowed in this folder.

`save.path <- "~/Desktop/Intensity_Pe_values_01012020.csv"` is the directory and file name where you want your results saved. It must be a csv.

`which.chan<- "54,55,61,62,78,79"              ##Channels in ROI (NO spaces, SEPARATE by commas)` These are the electrodes you want to extra data from. This will take the mean across electrodes, rather than each electrode separately. 

`epoch.begin.seg<- -400     ##Beginning of segment (e.g., -400; should ALWAYS be negative)` 
epoch.end.seg<- 800           ##End of segment (e.g., 800; should ALWAYS be positive)
startwin.ms<- 200              ##Begining of Adaptive Mean Window in ms
endwin.ms<- 400            ##End of Adaptive Mean Window in ms
start.meanwin.ms<- 200       ##Begining of Mean amplitude window in ms
end.meanwin.ms<- 400         ##End of Mean amplitude windown in ms
size.adp.ms<- 16              ##How many ms before/after to average around peak
samp.rate <- 250              ##Sampling rate in Hz (e.g., 250, 500, or 1000)
which.peak <- "pos"           ##Extract for negative peak (neg) or positive peak (pos)

