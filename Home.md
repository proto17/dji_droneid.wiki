How this work was done

Below are the overall steps taken:
- Signal collection
- Burst extraction
- Timing offset estimation
- Frequency adjustment
- Phase adjustment
- OFDM symbol extraction
- Scrambler generation and application

# Signal Collection
I used a DJI Mini 2 for my analysis.  Please keep in mind that not all drone models or firmware versions are always going to generate the same signal structure!

Once the drone was registered and powered on, I used GNU Radio with gr-fosphor to hunt for the Drone ID signal.  I knew ahead of time that it was a 10 MHz wide signal that came from the drone.  To help keep the signals from the controller from confusing me I placed the SDR next to the drone with the gain low, and the controller in another room.