---
layout: post
title: FPGA FM radio
excerpt: Receiving FM radio stations on an FPGA
---
![](/images/404.jpg)

I've recently been interested in digital signal processing and how FPGAs fit into that area, so I built this project to learn more about it. I demodulated FM broadcasts and played the audio in real time using an FPGA.

## The main parts
![](/images/Diagram.jpg)
There are 3 main parts: Analog front end to receive signals, FPGA to process the signals, and a speaker to hear the audio.

## Analog Front End
