How this work was done

Below are the overall steps taken:
- Signal collection
- Burst extraction
- Timing offset estimation
- Frequency adjustment
- Phase adjustment
- OFDM symbol extraction
- Scrambler generation and application

# Information Known Ahead of Time
There were some very important parameters that were known going in:

- Occupied bandwidth: ~ 10 MHz
- Modulation type: OFDM
- Burst duration: Very short (no actual number initially, just that it was only a few OFDM symbols)
- Frequency: Somewhere in 2.4 GHz

It was also known that the signal looked a lot like LTE, and used some LTE features.  What that ended up meaning is that the actual signal bandwidth was 15.36 MHz (LTE downlink signals with an occupied bandwidth of 10 MHz are actually 15.36 MHz wide [1].)

Also, the signal was known to come from the drone and not the controller

[1] https://www.rfwireless-world.com/Terminology/LTE-bandwidth-vs-sampling-frequency-vs-resource-block.html

# Signal Collection
I used a DJI Mini 2 for my analysis.  Please keep in mind that not all drone models or firmware versions are always going to generate the same signal structure!

Once the drone was registered and powered on, I used GNU Radio with gr-fosphor to hunt for the Drone ID signal.  To help with reducing unwanted interference I placed the SDR next to the drone with the RX gain set low, and the controller in another room.  Then I scrolled through 2.4 and 5.8 GHz looking for signals that were 10 MHz wide and bursty.

What I found from that was that there were a handful of frequencies that matched the description:
- 2.4595 GHz
- 2.4445 GHz
- 2.4295 GHz
- 2.4149 GHz
- 2.3995 GHz

This is likely not an exhaustive list, and I've heard that some drones also send DroneID in 5.8 GHz.

One issue with recording Drone ID is that it transmits very infrequently (about every 640 milliseconds), and hops around from frequency to frequency (see the list above).  So, if you want to capture bursts you might have to record for several minutes, which at a sampling rate of 15.36 MSPS (more on this later) is 61.44 MBytes per second for complex shorts, or 128.88 MBytes per second for floats.  A better way to do this is to record only when the signal is active on the current frequency.  This can be done easily with `osmocom_fft` from `gr-osmosdr` [2] using `gr-fosphor` [3].  The use of `gr-fosphor` is important here as the normal FFT that you get by running `osmocom_fft` isn't going to update fast enough to see very short (in time) bursting signals.  Using `gr-fosphor` will allow you to see those bursts that the normal FFT will miss.  But, this does require either a GPU or and OpenCL supporting CPU.

Unfortunately for me, `gr-fosphor` was not playing nice with my computer when running under Qt, so that made `osmocom_fft -F` useless for my case.  So, I wrote a GNU Radio flow graph (see below) that allowed me to choose when to start recording by pressing and holding a button in the Qt UI.  

![image](https://user-images.githubusercontent.com/4240543/162871929-e17b73fc-2e7b-4475-9133-92a9c5c1ec70.png)

Some things of note about the graph:

The sample rate is twice the required rate to make the recording as accurate as possible.  When trying to reverse engineer a signal, it's best to record at the highest sampling rate you reasonably can so long as you don't have to sacrifice dynamic range (ie. drop to a lower sample size)

The output file is going to `/dev/shm`.  You need to be able to write the samples to a file as fast as they are coming in.  As mentioned earlier, the data rates involved in recording high sample rate signals can be a bit too much for a normal hard drive.  So, to ensure that disk IO does not cause samples to be dropped, `/dev/shm` is used as it maps directly to RAM without having to touch the hard drive.  If you have a sufficiently fast NVMe drive, and the OS isn't using it actively, then you can try that too.  Do be aware that if you fill `/dev/shm` up, your OS might start doing strange things as some applications (Google Chrome for example) use `/dev/shm` to store temporary files.

So, using that graph I was able to collect several frames with the files stored in `/dev/shm`.

[2] https://github.com/osmocom/gr-osmosdr

[3] https://github.com/osmocom/gr-fosphor

= Burst Extraction
With a recording in hand, it's time to find when the burst starts and how long it's active for.  To view signals this way I prefer to use `baudline` [4].  It's an amazing tool considering it's free.  

Heads up: The images below are going to have *tiny* font settings.  This is an issue with `baudline` on HiDPI displays and I don't have an easy fix.  So apologies in advance!

Before opening the collected file, run `baudline`, right click in the main window, and select `Process` -> `Transform Size` and click `65536`.  This needs to be done if your file is over a few hundred MBytes or the app will just crash after trying to open the file. 

Now right click in the main window again and select `Input` and click `Open File`.  The navigation menu is *very* old school.  The left side is directories, and the right side is files.  Navigate to where you saved the collect using the left pane, and the select the file by clicking it once in the right pane.  Then make sure that the `File Format` dropdown is `Raw` and click `Open`.  Failing to change the file format will result in an error when you click `Open`

![image](https://user-images.githubusercontent.com/4240543/162873611-71b995eb-aaa1-47a3-9c98-5e504a6441d1.png)


A new window will pop up with the signal parameters.  From top to bottom:
- `Decompression`: `Auto Magic`
- `Initial Byte Offset`: `0`
- `Sample Rate`: Change to `Custom` and enter the sample rate (in Hz) of your collected file (mine was 30720000)
- `Channels`: `2` and check both `Quadrature` and `Flip Complex`
