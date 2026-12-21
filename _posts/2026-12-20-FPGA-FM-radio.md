---
layout: post
title: FPGA FM radio
excerpt: Receiving FM radio stations on an FPGA
---
![](/images/404.jpg)

I've recently been interested in digital signal processing and how FPGAs fit into that area, so I built this project to learn more about it. I demodulated FM broadcasts and played the audio in real time using an FPGA, and can change stations using the buttons.

## The Main Parts
![](/images/Diagram.png)
There are 3 main parts: Analog front end to receive signals, FPGA to process the signals, and a speaker to hear the audio.


## Analog Front End
![](/images/frontend.png)
The analog front end consists of an antenna, bandpass filter for the FM band (88-108 MHz), 20 dB amplifier, and balun. 

## Using Differential Signals as an ADC
Normally in a system like this you would use an ADC to digitize the RF signal. However ADC chips are expensive and would have added a lot of complexity. The FPGA's LVDS (differential signal) pins connect to a high speed comparator that behaves like a 1-bit ADC. It takes two differential signals as input, and outputs 1 or 0 depending on which signal has higher voltage.  This solution works for FM demodulation because it conserves the frequency of the signal. 
![](/images/lvds.png)

## Bandpass filter
In this design I sampled at 80 MHz, which is undersampling the 88-108 MHz FM band.  At 80 MHz, the FM band fits into the 3rd Nyquist zone at 80-120 MHz.  For example, a 100 MHz signal sampled at 80 MHz will "fold" to 20 MHz, which falls below 40 MHz, so it satisfies sampling theorem. To achieve this, a bandpass filter is needed to stop the signals outside the FM band, or else they will interfere with the folded signal.  The filter also reduces other strong signals like AM radio or cellular towers.
## Amplifier
Because the signal from the antenna might be too weak for the FPGA input to detect, I used a 20 dB amplifier to boost the signal.  
## Balun
I designed a custom PCB in KiCad to hold the balun and plug into one of the FPGA PMOD connectors.  The balun converts an unbalanced RF signal into a balanced signal, which connects to a pair of LVDS pins on the FPGA. It also adds a +1.25V DC bias to protect the pins from negative voltage.  

## Digital Signal Processing
I used MATLAB and Simulink to design and simulate the system, which are very useful for implementing DSP blocks in HDL. First, the LVDS comparator digitizes the analog signal into a stream of 1's and 0's.  Next, the digitized signal is multiplied by sine and cosine waves tuned to a chosen station, which results in the I and Q signals.  Then, the I and Q signals are decimated down to a lower frequency.  To demodulate the signal, the phase of the signal is calculated using I and Q, then the phase is differentiated, resulting in the original audio signal.  Lastly, the audio signal is filtered and converted to a PWM wave with varying duty cycle, so a digital pin can output the signal and play it on a speaker.
## Quadrature Mixer
## Decimator
## Demodulation Using Phase and Derivative
## Audio Output
