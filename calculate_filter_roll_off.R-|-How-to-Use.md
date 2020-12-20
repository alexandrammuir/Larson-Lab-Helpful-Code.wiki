The script titled "calculate_filter_roll_off.R" is a script that allows you to enter various parameters of your filters (as implemented in NetStation) and it will automatically calculate the filter roll off.

**You may be asking yourself...what is filter roll off?**

Well....to understand this question let's briefly go over what a filter is / why we filter our data. As much as we try to collect the cleanest EEG signal possible, there is always a bit of noise in our signal. The EEG signal is composed of a bunch of different frequencies oscillating over and over again. We are interested in some frequencies....and other frequencies just muddy the picture. Additionally, due to settings of our amplifier (that box that you plug the EEG net into), some really high frequencies actually get distorted and look like low frequencies (and vice versa). The big picture is that _we are not interested in these frequencies_ , and as such, part of our data cleaning process is to filter out "unwanted" frequencies.

There are many different types of filters, but we usually use one high-pass filter and one low-pass filter. High-pass filters are usually set around 0.05 or 0.1, meaning that all **below** 0.05 or 0.1 are removed from the EEG signal. All other "higher" frequencies are allowed to pass. A low-pass filter is the opposite, where all frequencies **above** the frequency cut off (often 15 Hz or 30 Hz in our case) are taken out of the signal. 

However, due to complexity in the signal, filtering is not as easy as setting a 15 Hz low-pass filter and then taking out frequencies 15.0000001 Hz and higher. As such, we create a window around the frequency cutoff where we slowing removing more and more of the frequency signal. For example, if your cut-off is 15 Hz, and we create a buffer around that cut-off, the amplitude of 20 Hz will be attenuated 100% (completely taken out), 17 Hz signal might be attenuated by 75%, 15 Hz by 50%, and 13 Hz by 35%, and then 0% (signal is unchanged) by 0 Hz (see Figure 5.1 in Dr. Luck's book for a visual representation). The steepness of this attenuation (how fast we get to 100% gone after the cutoff) is called the "roll-off". 

As far as I know, there is no real "desired" roll-off. However, we always want to include our roll-off in published papers, as it allows readers to better characterize what changes we made to the data. From Keil et al., 2014 we expect all of our papers to have the following: "**Recording settings. **The settings of recording devices should be
reported in sufficient detail to allow replication. At minimum,
parameters should include **resolution of the analog-to-digital converter** and the **sampling rate**. In addition, any **online filters** used during data recording must be specified, including the **type of filter**
and **filter roll-off** and **cut-off values** (stated in dB or specifying whether cut-off is the half-power or half-amplitude value)..." [https://onlinelibrary.wiley.com/doi/pdf/10.1111/psyp.12147](https://onlinelibrary.wiley.com/doi/pdf/10.1111/psyp.12147)

This is a very simplified explanation of filters & roll-off. For more information please see Dr. Luck's ERP book: Chapter Five.

**How do we calculate roll-off??**

Unfortunately, Net Station at this time does not automatically provide you with the roll-off of filters. However, you can calculate it easily with this script! 

To use the script, you will need to download the file and open it in R Studio.

There are 8 values you as the user need to input to calculate roll-off. All of these values can be found in your NetStation filter when you click "Options"

First, for your high-pass filter enter:

`passgain` in dB

`stopgain` in dB

`rolloff` in Hz. As a note, we want roll-off in db/octave rather than Hz.

`high_freq` This is your cut-off value that your filter is set to.

For your low-pass filter, enter the same values. 

Then, run the script! At the end, you will see a message that clear spells out all of the parameters of your filters.
