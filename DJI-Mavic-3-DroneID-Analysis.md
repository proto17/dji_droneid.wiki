This page outlines the work done to get from the DJI Mini 2, to the DJI Mavic 3

# Initial Analysis

The first thing do to is have a look at an example collect's time domain.

Step one here is to load the collected samples into MATLAB.  I was provided a collect of a single burst that was done with a very high SNR at 15.36 MSPS.  The following code will load the samples (using the functions in this repo) and plot the time domain

```matlab
clear all;

burst = read_complex('collect.fc32', 0, Inf, 'single');
figure(1); plot(10 * log10(abs(burst).^2)); title('Orig Time Domain dB');
```

The code above produces:

![mavic_3_time_domain](https://user-images.githubusercontent.com/4240543/188513696-a7d5c3b5-76c1-4beb-88c9-59f31e19bddb.svg)

The image above shows that there are now 4 ZC sequences, and it looks like they are both repeated.  The two on the right appear to be the same root 600 sequences from the DJI Mini 2, and the ones on the left look a lot like the root 147 sequences, but the structure is harder to see.  So, to test the theory, first look for the root 600 sequence:

```matlab
% Few required constants
sample_rate = 15.36e6;
carrier_spacing = 15e3;
fft_size = sample_rate / carrier_spacing;
data_carrier_indices = get_data_carrier_indices(sample_rate);

%% Create the root index 600 ZC sequence for time domain correlation
% Create the frequency domain ZC sequence with root 600 and remove the middle sample
zc_600 = reshape(exp(-1j * pi * 600 * (0:600) .* (1:601) / 601), [], 1);
zc_600(301) = [];

zc_600_samples_fd = zeros(fft_size, 1);
zc_600_samples_fd(data_carrier_indices) = zc_600;

zc_600_samples_td = ifft(fftshift(zc_600_samples_fd));
```