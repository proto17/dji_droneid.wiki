Placeholder page.  A more detailed page will eventually be created.

Short version is:
1. Make sure you don't have a WiFi drone!!!!  This is **VERY** important
2. Make sure you have compiled [remove_turbo](../blob/main/cpp/remove_turbo.cc)
3. Power on the drone (shouldn't need the controller to be on)
4. Tune to one of the known [frequencies](../wiki/#signal-collection)
5. Set the sample rate to 15.36e6 (15.36 million samples per second)
6. Record samples using whatever tool you use for your SDR (hackrf_transfer, uhd_rx_cfile, osmocom_fft, etc) for at least a few seconds
7. Run samples through [process_files.m](../blob/main/matlab/updated_scripts/process_file.m)
   - Update [these lines](../blob/main/matlab/updated_scripts/process_file.m#L36-L39) to match your recording
8. Profit!

You may not have gotten any bursts.  Annoyingly DroneID hops over a **lot** of frequencies.  So, the odds of you getting hits in your recording is slim.  This was the primary motivation for the GNU Radio module.  It would take care of detection and would just save each burst to disk for later processing with MATLAB.