This page details how to use the ept_compile scripts. These scripts run in Matlab, and were graciously written by Dr. Peter Clayson. You will notice that there are many different versions of the ept_compile script uploaded here. 

`ept_compile_12_18_20_master.m` is the master version of the code.

`ept_compile_12-18-20_nonoise_master.m` is the master version that will not error out when a particular subject has 0 trials in one category. For example, if you are looking at the ERN (we look at correct and error trials) and a person was 100% accurate (has no ERN trials) then the script will not stop at this person like it will in the other master script. This can be useful to a certain extent, however, you will run into errors later on, and (typically) we cannot use this person for analyses. 

`ept_compile_12_18_20_ERN.m` these files labeled with a component name have been modified for that specific component. Specifically, the body of the script has been edited to extract values from the correct electrodes. 

**What does this script do??**

So, in order to understand what this script does we need a little refresher on reliability. We _love_ reliable data. Why, you ask?! Because unreliable data is not replicable....and when science is not replicable we are all sad. Without reliable data, we cannot truly get closer to understand the phenomena we are striving to understand. Additionally, unreliable data produce *unreliable results*. Nobody, and I mean nobody, wants unreliable results.  

When we talk about reliability in the context of EEG studies, we mainly look at how consistent ERP amplitude is across the duration of a task. When a participant sits down in our (mildly uncomfortable) wooden chair, we collect an ERP amplitude at many different trials across a task. In order to analyze these data, we usually take the average of all of these trials to get one single value of ERP amplitude per person. However, if on a trial by trial basis the person's amplitude is _all over the place_ there is a good chance that their EEG signal is being driven by noise and not actual brain oscillatory activity! This is a massive problem, because we are now analyzing noise rather than brain activity. 

So, Dr. Clayson has developed some software (often referred to as the ERA Toolbox) that allows us to estimate the trial-by-trial reliability of our EEG data. This is *awesome* and we always report reliability in our papers. Additionally, if a participant's data is deemed unreliable, we remove them from further analyses. 

In order to use the toolbox, we need a csv file that contains ERP amplitude at each and every trial for the task. For example, if we were looking at the ERN using a 300 trial flanker task in 20 participants, our csv would have 6,000 rows of ERP amplitudes. We use the `ept_compile` scripts to extract this single trial data. 

**How do I use the script?**

First, download your desired script locally, and open in Matlab. 

There are a couple of variables you need to change. First, point the script towards where your EPT files are located. These files have been artifact corrected in the supercomputer and *must* be re-referenced and baseline corrected!! 

`%directory where .ept files are located
wrkdir = '/Users/peterclayson/Desktop/forPeter';` 

Next, tell the script where you want your csv to be saved, and what you want the csv to be called
`%directory and name of spreadsheet
savefile = '/Users/peterclayson/Desktop/test.csv';`

You will want to specify if your ERP component is positive or negative. For example, the ERN is negative (put -1) while the Pe is positive (put +1). 
`%specify polarity of ERP component
pol = -1; %(1 = positive component, -1 = negative component)`

This is where it gets a bit tricky. _Be careful with these timings, and think critically!!_

We need to tell the script where our baseline period is:

`baseline = 50; %in samples`

This is in samples. **Usually** we sample every 4 ms, but that is not always the case. So if we sample every 4 ms and our baseline is 200 ms, then our baseline is 50. It is important to note that this goes from the beginning of the epoch. So if our epoch is -400 ms to 800 surrounding a response event, if we put our baseline as 50 the baseline will be -400 ms to -200 ms.

Next we need to tell the script where our amplitude window should start: 

`samp.min = baseline + 50; %in samples (minimum window to use for adaptive mean)`

This will take our baseline as previously defined (50 samples in this case) and then add 50 more 4 ms chunks to get to our beginning window of interest. So we go -400 to -200 for our baseline plus another 200 ms (50 chunks) to get to 0 ms (in this example). Change the 50 as needed to get to your window of interest.

We also need to tell the script where the window of interest ends:

`samp.max = baseline + 75; %in samples (maximum window to use for adaptive mean)`

This the baseline as previously defined plus 75 more 4 ms chunks to get to 100 ms, which is the end of our window of interest for the ERN. Change as needed. 

Lastly, we need to specify our sample rate, which is more likely than not, 4 ms. 
`sizeadpmean = 4; %in samples`

After this, if you have downloaded the correct script, you don't need to touch anything else. When you run the script, the command window should tell you what file you are on. Once all files have been read and amplitude extracted, your csv should be saved in the path specified above. You are now ready to use the ERA Toolbox and estimate reliability of your data!!

Here are some of Dr. Clayson's papers that cover this topic in detail. Give them a read! 
[https://pubmed.ncbi.nlm.nih.gov/27769878/](https://pubmed.ncbi.nlm.nih.gov/27769878/)
[https://pubmed.ncbi.nlm.nih.gov/27619493/](https://pubmed.ncbi.nlm.nih.gov/27619493/)

**Need a new ERP component??**

If the specific ERP component you are analyzing does not have an ept_compile script, you will need to make a copy and create a new one. As a note, it is actually always a good idea to run a copy of the code rather than directly from the master. 

Once you make your own copy of the master, you will change all variables as detailed above. Then, you need to ensure that the script is pulling from the correct electrodes. The master script is written to pull from electrodes 6, 7, 106, & 129. If you want your script to pull from 51, 52, 53, & 54 for example, anywhere you see 6, 7, 106, & 129 you would change to 51, 52, 52, & 54. 

For example -- the following code chunk looks like this originally: 
`[peakamp6, peaklat6] = max(EPdata.data(6, ...
                samp.min:samp.max, j)); 
            [peakamp7, peaklat7] = max(EPdata.data(7, ...
                samp.min:samp.max, j));
            [peakamp106, peaklat106] = max(EPdata.data(106, ...
                samp.min:samp.max, j));
            [peakamp129, peaklat129] = max(EPdata.data(129, ...
                samp.min:samp.max, j));`

 `peakamp = mean([peakamp6 peakamp7 peakamp106 peakamp129]);`

But changed would look like this:

`[peakamp51, peaklat51] = max(EPdata.data(51, ...`
                `samp.min:samp.max, j)); `
            `[peakamp52, peaklat52] = max(EPdata.data(52, ...`
                `samp.min:samp.max, j));`
            `[peakamp53, peaklat53] = max(EPdata.data(53, ...`
                `samp.min:samp.max, j));`
            `[peakamp54, peaklat54] = max(EPdata.data(54, ...`
                `samp.min:samp.max, j));`
`peakamp = mean([peakamp51 peakamp52 peakamp53 peakamp54]);`

You can add as many electrodes as you need. For example, if we wanted to add 55 and 56 it would look like this:

`[peakamp51, peaklat51] = max(EPdata.data(51, ...
                samp.min:samp.max, j)); 
            [peakamp52, peaklat52] = max(EPdata.data(52, ...
                samp.min:samp.max, j));
            [peakamp53, peaklat53] = max(EPdata.data(53, ...
                samp.min:samp.max, j));
            [peakamp54, peaklat54] = max(EPdata.data(54, ...
                samp.min:samp.max, j));
[peakamp55, peaklat55] = max(EPdata.data(55, ...
                samp.min:samp.max, j));
[peakamp56, peaklat56] = max(EPdata.data(56, ...
                samp.min:samp.max, j));`
`peakamp = mean([peakamp51 peakamp52 peakamp53 peakamp54 peakamp55 peakamp56]);`

These changes will pull from your electrodes of interest, therefore capturing the correct data.




