# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Image Processing Lab
### Thomas Anderson / Abraham Santiago
---
The Image Processing lab interfaces with the following:

* User LEDs and push buttons of the TI MSP432 LaunchPad
* Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.


## Overview
This lab serves as an introduction to show how to integrate a 128x160 SPI color LCD (ST7735R) with the MSP432P401R LaunchPad and use it to display images. Also being able to represent color images and storing them, and also applying the Sobel edge detection algorithm to the images.

## Components
<b>Description</b> | <b>Quantity</b> | <b>Manufacture</b>
--- | --- | ---
USB-A to Micro-USB Cable | 1 | N/A
MSP432 LaunchPad | 1 | Texas Instruments
Breadbord | 1 | N/A
Jumper Wires | 1| N/A
1.8' Color TFT LCD Display (ST7735R) | 3 | Adarfruit

## Theory
The LCD is controlled over SPI using the EUSCI_A3 module of the MSP432 with SPI Mode 0, chip select active low, SCLK frequency at 4 MHz, and MSB first. The image pixels is converted to an array. The buttons will be handling the cycling of the image that gets displayed.

<b>Key Concepts</b>
SPI communications between the MSP432 and the ST7735 LCD controller Sobel edge detection application on images. The images using 16-bit RGB565/BGR565 color representation and being able to stor the images in an array and displaying them on the LCD screen. Detecting button presses and using state variables to decide which screen will be displayed.

## Analysis and Results
Task 1 cycled between the cat and pikachu images with the label "Current" and LED1 OFF when S1 was pressed. When S2 was pressed it displayed the current image's edge by using Sobels algorithm.
Task 2 added another step to the code. When S2 was pressed a second time it displayed a first name, last name, and a color.

## Know Issues or Limitations
We gained a thorough understanding of all the concepts in the lab and successfully demonstrated the entire lab working without bugs. Only one edge detected image fits in SRAM, so the edges are recomputed every time it gets displayed so a delay is added to allow enough time for proper image processing.   

## Author Contribution
We both completed every component of the lab and worked on the report together.    s

## References

[MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit User's Guide](https://docs.rs-online.com/3934/A700000006811369.pdf)

[MSP432P401R Datasheet](https://www.ti.com/lit/ds/slas826e/slas826e.pdf)

[Robot Systems Learning Kit (TI-RSLK) User Guide](https://www.ti.com/lit/pdf/sekp166) 


