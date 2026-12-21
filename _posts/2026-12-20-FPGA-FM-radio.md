---
layout: post
title: FPGA FM radio - Demodulating FM Broadcasts on an FPGA
image: /images/IQplane.png
---

I've recently been interested in digital signal processing and how FPGAs fit into that area, so I built this project to learn more about it. It demodulates FM broadcasts from 88-108 MHz and plays the audio in real time using an FPGA, and can change stations using the buttons.  I used the FPGA's differential signaling comparator to avoid using a high speed ADC, and made use of pipelining to close timing at 80 MHz. All the project files are [here](https://github.com/tf2029/FPGA-FM-radio).

## Skills used
- MATLAB and Simulink
- Vivado
- Verilog and VHDL
- RF circuit design

<iframe src="https://www.youtube.com/embed/HT5IvAEsgtI" title="FPGA FM radio demo" style="width: 100%; aspect-ratio: 16 / 9; border: 0;" allowfullscreen></iframe>

## The Main Parts
![](/images/Diagram.png)
There are 3 main parts: 
1. Analog front end
2. FPGA (Digilent Arty-S7-25)
3. Speaker

## Analog Front End
![](/images/frontend.png)
The analog front end consists:
1. Antenna, a telescopic FM antenna
2. Bandpass filter for the FM band (88-108 MHz)
3. 20 dB amplifier
4. Balun

### Using Differential Inputs as an ADC
Normally in a system like this you would use an ADC to digitize the RF signal. However ADC chips are expensive and would have added a lot of complexity. The FPGA's LVDS (differential signal) pins connect to a high speed comparator that behaves like a 1-bit ADC. It takes two differential signals as input, and outputs 1 or 0 depending on which signal has higher voltage.  This solution works for FM demodulation because it conserves the frequency of the signal. 
![](/images/lvds.png)

### Bandpass filter
In this design I sampled at 80 MHz, which is undersampling the 88-108 MHz FM band.  At 80 MHz, the FM band fits into the 3rd Nyquist zone at 80-120 MHz.  For example, a 100 MHz signal sampled at 80 MHz will "fold" to 20 MHz, which falls below 40 MHz, so it satisfies sampling theorem. To achieve this, a bandpass filter is needed to stop the signals outside the FM band, or else they will interfere with the folded signal.  The filter also reduces other strong signals like AM radio or cellular towers.
### Amplifier
Because the signal from the antenna might be too weak for the FPGA input to detect, I used a 20 dB amplifier to boost the signal.  
### Balun
I designed a custom PCB in KiCad to hold the balun and plug into one of the FPGA PMOD connectors.  The balun converts an unbalanced RF signal into a balanced signal, which connects to a pair of LVDS pins on the FPGA. The PCB also adds a +1.25V DC bias to protect the pins from negative voltage.  There's also an RF limiter for extra protection.

## Digital Signal Processing
I used MATLAB and Simulink to design and simulate the system, and I used HDL coder which implements DSP blocks in HDL. Here's how the system works:

1. **LVDS sampling**: the signal is digitized to a stream of 1's and 0's with an 80 MHz clock
2. **Quadrature Mixer**: the signal is multiplied by cos(2πft) and −sin(2πft) at the chosen station's frequency, shifting the station down to baseband and splitting it into I and Q signals
3. **Decimators**: the I and Q signals are decimated and run through lowpass filters to reduce the sampling frequency to 625 kHz and to get rid of unwanted frequencies
4. **Demodulation**: the phase angle of the signal is found with atan2 using CORDIC, and then the phase angle is differentiated to get the demodulated signal
5. **Output filtering**: The resulting audio signal goes through a lowpass filter, then downsampled from 625 kHz to 48 kHz, and then through a deemphasis filter to get rid of FM broadcast preemphasis
6. **Modulate to PWM**: The audio signal is modulated to a 312.5 kHz PWM signal using varying duty cycle

In the design all the discrete-time filters are pipelined for better throughput and the design runs at 80 MHz with a WNS of 0.210 ns.  Before pipelining, my design wasn't even close to reaching 80 MHz with a WNS of 200 ns, so pipelining was very necessary here.  
### Quadrature Mixer
![](/images/Mixer.png)
The quadrature mixer calculates I and Q from the incoming signal.  It uses a phase accumulator that steps a certain value depending on what station you want to tune to, every clock cycle.  For example if you want to tune to 100 MHz, using an 80 MHz clock, it would increment (100/80) - 1 or 0.25 radians per cycle.  The phase accumulator wraps from 0 - 2π radians so it doesn't go forever.  Then the phase accumulator is fed into a lookup table for sine and cosine, to generate approximate sine and cosine waves. Next, the digital signal is multiplied by -cosine and sine, to get I and Q respectively.  However, instead of 1 and 0, 1 and -1 is used so the average value is 0, which removes DC bias from the signal.  Instead using multipliers, it uses a switch because multiplying by 1 or -1 either keeps the same number or flips the sign.  
### Decimator
![](/images/decimator.png)
The decimator uses a 128 tap, 1 stage CIC filter, and a Hamming FIR lowpass filter to process the I and Q signals. The CIC filter adds the past 128 samples and outputs the result every 128 samples, downsampling the sampling frequency from 80 MHz to 625 kHz.  Next, the CIC output is divided by 128 to get the average value of the last 128 samples, so its similar to a moving average filter.  I used a shortcut where dividing by 128 is a arithmetic shift in binary, which saves a lot of resources.  Lastly, the signal goes through a lowpass filter with a cutoff of 110 kHz.  FM stations in the US broadcast with +/-75 kHz frequency deviation, but sidebands can extend up to +/-180 kHz, so a 110 kHz cutoff preserves the main sidebands.  
### Demodulation Using Phase and Derivative
![](/images/demod.png)

I used this well known algorithm to demodulate the FM signal.  atan2(Q,I) was calculated using CORDIC, which is an algorithm that uses only addition and bit shifts, making it very fast on FPGAs. The resulting phase also has to be unwrapped, which converts a wrapped phase between -π and π into a smooth continuous phase.  Lastly, the derivative is calculated using a FIR difference filter and the gain is applied, resulting in the demodulated signal. I suspect the audio signal was very noisy because the 1 bit ADC produces very sharp transitions, making the derivative unstable at those transitions.

### Output Filtering
![](/images/audio.png)
The signal is still very noisy after demodulating, so some more filtering is needed. After demodulating the signal, the signal goes through a lowpass filter with a 10 kHz cutoff.  FM radio stations usually broadcast audio up to 15 kHz, so the 10 kHz cutoff preserves most of the audio. I found that decreasing the cutoff helped reduce static a bit.  Then the signal gets downsampled to 48 kHz, because the new signal is only at 15 kHz.  Lastly, the signal goes through a deemphasis filter to undo signal preemphasis.  FM radio stations in the US add a preemphasis filter to boost signals above 2.12 kHz, which helps reduce static at high frequencies. 

### PWM Signals and Audio Output
![](/images/pwm.png)
The FPGA board I used doesn't have a DAC, so the only way to get the audio out is modulating it with a PWM signal.  A 312.5 kHZ PWM signal is generated, well above 48 kHz, and the duty cycle of the wave is scaled depending on the amplitude of the audio signal.  On the outside of the FPGA, I built a simple RC lowpass filter with a cutoff of 23 kHz to smooth out the PWM pulses.  FINALLY, the signal goes through a simple amplifier I built with an LM386 and speaker and plays the audio out loud.

## Conclusion
I was able to receive stations up to 30 miles away with this setup, and it works beautifully with nearby stations with crystal clear audio.  I think the system is held back by the analog parts, especially the audio amplifier and the antenna, so in the future I would like to improve them.  The 1-bit sampling method could possibly used for other SDR purposes like a satellite receiver, or maybe for transmitting.

