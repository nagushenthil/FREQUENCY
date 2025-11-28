# SIMULATION OF FREQUENCY DIVISION MULTIPLEXING (FDM) AND DEMULTIPLEXING USING SCILAB
### AIM:

To write a Scilab program to simulate frequency division multiplexing and demultiplexing for six different frequencies, and verify the demultiplexed outputs correspond to the original signals.

### EQUIPMENTS Needed

Computer with Scilab installed

### ALGORITHM

Define six different frequencies to generate six sine wave signals.

Generate the time vector to represent time samples.

Compute six sine signals for each frequency over the time vector.

Frequency Division Multiplexing: sum all six sine signals to make one multiplexed signal.

Frequency Division Demultiplexing: for each frequency, multiply the multiplexed signal by a sine wave of that frequency (mixing), then apply a lowpass filter to extract the baseband (original) signal.

Plot original signals, multiplexed signal, and demultiplexed signals for verification.

### PROGRAM

```
t = linspace(0, 1, 1000);
fs = 1000;

freqs = [6 11 17 23 29 36];
amps = [1 2 3 4 5 6];

signals = zeros(6, length(t));
for i = 1:6
    signals(i,:) = amps(i) * sin(2*%pi*freqs(i)*t);
end

fdm_signal = zeros(1, length(t));
for i = 1:6
    fdm_signal = fdm_signal + signals(i,:);
end

order = 50;
cutoff_freq = 10 / (fs/2);
h = ffilt("lp", order, cutoff_freq);

demux = zeros(6, length(t));
for i = 1:6
    mixed = fdm_signal .* sin(2*%pi*freqs(i)*t);
    demux(i,:) = filter(h, 1, mixed);
end

scf(1);
clf;
for i = 1:6
    subplot(3,2,i);
    plot(t,signals(i,:));
    title("Original Signal f=" + string(freqs(i)));
end

scf(2);
clf;
plot(t,fdm_signal);
title("FDM Signal");

scf(3);
clf;
for i = 1:6
    subplot(3,2,i);
    plot(t,demux(i,:));
    title("Demultiplexed Signal f=" + string(freqs(i)));
end


```

### GRAPH:
![WhatsApp Image 2025-11-28 at 22 38 10_7fc7dde0](https://github.com/user-attachments/assets/656bded8-50f0-4d41-846d-d79a1f7448ac)

![WhatsApp Image 2025-11-28 at 22 38 10_b358c40b](https://github.com/user-attachments/assets/c0084388-1b02-4bb5-9ed6-ae97610b2543)
![WhatsApp Image 2025-11-28 at 22 38 11_fd447505](https://github.com/user-attachments/assets/b41cdc08-4b53-4a4f-b280-e660e8a17c4a)


### TABULATION:
![WhatsApp Image 2025-11-28 at 22 38 11_43db8fd4](https://github.com/user-attachments/assets/8f0815d8-07bc-489d-a866-58e5d0108300)


### RESULTS:

The program successfully simulates FDM and demultiplexing for multiple frequency signals with filtering to recover original signals accurately in Scilab.
