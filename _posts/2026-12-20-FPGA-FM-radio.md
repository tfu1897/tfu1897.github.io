---
layout: post
title: FPGA FM radio
excerpt: Receiving FM radio stations on an FPGA
---
![](/images/404.jpg)

I've recently been interested in digital signal processing and how FPGAs fit into that area, so I built this project to learn more about it. I demodulated FM broadcasts and played the audio in real time using an FPGA, and can change stations using the buttons. 

## Skills used
- MATLAB and Simulink
- Vivado
- Verilog and VHDL
- RF circuit design

## The Main Parts
![](/images/Diagram.png)
There are 3 main parts: Analog front end to receive signals, FPGA to process the signals, and a speaker to hear the audio.


## Analog Front End
![](/images/frontend.png)
The analog front end consists of an antenna, bandpass filter for the FM band (88-108 MHz), 20 dB amplifier, and balun. 

### Using Differential Signals as an ADC
Normally in a system like this you would use an ADC to digitize the RF signal. However ADC chips are expensive and would have added a lot of complexity. The FPGA's LVDS (differential signal) pins connect to a high speed comparator that behaves like a 1-bit ADC. It takes two differential signals as input, and outputs 1 or 0 depending on which signal has higher voltage.  This solution works for FM demodulation because it conserves the frequency of the signal. 
![](/images/lvds.png)

### Bandpass filter
In this design I sampled at 80 MHz, which is undersampling the 88-108 MHz FM band.  At 80 MHz, the FM band fits into the 3rd Nyquist zone at 80-120 MHz.  For example, a 100 MHz signal sampled at 80 MHz will "fold" to 20 MHz, which falls below 40 MHz, so it satisfies sampling theorem. To achieve this, a bandpass filter is needed to stop the signals outside the FM band, or else they will interfere with the folded signal.  The filter also reduces other strong signals like AM radio or cellular towers.
### Amplifier
Because the signal from the antenna might be too weak for the FPGA input to detect, I used a 20 dB amplifier to boost the signal.  
### Balun
I designed a custom PCB in KiCad to hold the balun and plug into one of the FPGA PMOD connectors.  The balun converts an unbalanced RF signal into a balanced signal, which connects to a pair of LVDS pins on the FPGA. It also adds a +1.25V DC bias to protect the pins from negative voltage.  

## Digital Signal Processing
I used MATLAB and Simulink to design and simulate the system, which are very useful for implementing DSP blocks in HDL. With the whole system running with a 80 MHz clock, the LVDS comparator digitizes the analog signal into a stream of 1's and 0's each clock cycle.  Next, the digitized signal is multiplied by sine and cosine waves tuned to a chosen station, which results in the I and Q signals.  Then, the I and Q signals are decimated down to a lower frequency.  To demodulate the signal, the phase of the signal is calculated using I and Q, then the phase is differentiated, resulting in the original audio signal.  Lastly, the audio signal is filtered and converted to a PWM wave with varying duty cycle, so a digital pin can output the signal and play it on a speaker. 
### Quadrature Mixer
The quadrature mixer calculates I and Q from the incoming signal.  It uses a phase accumulator that steps a certain value depending on what station you want to tune to, every clock cycle.  For example if you want to tune to 100 MHz, using an 80 MHz clock, it would increment (100/80) - 1 or 0.25 radians per cycle.  The phase accumulator wraps from 0 - 2π radians so it doesn't go forever.  Then the phase accumulator is fed into a lookup table for sine and cosine, to generate an approximate sine and cosine waves. Next, the digital signal is multiplied by -cosine and sine, to get I and Q respectively.  However, instead of 1 and 0, 1 and -1 is used so the average value is 0, which removes DC bias from the signal.  Instead using multipliers, it uses a switch because multiplying by 1 or -1 either keeps the same number or flips the sign.  
![](/images/Mixer.png)
### Decimator
The decimator uses a 128 tap, 1 stage CIC filter, and a Hamming FIR lowpass filter to clean up the I and Q signals and switch to a lower sampling frequency. The CIC filter adds the past 128 samples and outputs the result every 128 samples, downsampling the sampling frequency from 80 MHz to 625 kHz.  Next, the CIC output is divided by 128 to get the average value of the last 128 samples, so its similar to a moving average filter.  I used a shortcut where dividing by 128 is a arithmetic shift in binary, which saves a lot of resources.  Lastly, the signal goes through a lowpass filter with a cutoff of 110 kHz.  FM stations in the US broadcast with +/-75 kHz frequency deviation, but sidebands can extend up to +/-180 kHz, so a 110 kHz cutoff preserves the main sidebands.  
![](/images/decimator.png)
### Demodulation Using Phase and Derivative
### Audio Output
## Extra: Speaker and Amplifier
