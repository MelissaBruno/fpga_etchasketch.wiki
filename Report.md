## Overview

Our goal was to replicate an Etch-A-Sketch using an Altera II DE2 FPGA board. The FPGA will output signals to a VGA monitor from an SP/2 keyboard.


Items used to create this project:
* Altera II DE2-115 board and power cable
* VGA cable and monitor
* SP/2 keyboard
* USB cable for uploading to board
* Quartus II software


**To use our Etch-a-Sketch**: Use the keyboard keys W, A, S, D, to move the drawing pixel up, left, down, and right, respectively. Pressing the spacebar will clear the screen. The keys R, G, and B, will change the colors of the drawing pixel to red, green, or blue, respectively. Turning all three on creates a black pixel, or turning all three off will create a white pixel.


## Background

### What is an etch-a-sketch?

An Etch-a-Sketch is a popular mechanical toy that has two knobs controlled by a user. These knobs scrape a stylus across a glass screen coated in aluminum dust, drawing a dark line in its wake. By shaking the entire device, the aluminum powder is redistributed across the screen and any image is “erased”. Essentially, an Etch-a-Sketch is a mechanical drawing tool that creates one, continuous contour line.


### Capabilities of Our System

In order to recreate an Etch-a-Sketch with an FPGA board, we first had to determine what it is that we needed our system to do. We defined the following capabilities:

* Output a display on a VGA monitor. The display will consist of a solid background and a pixel that draws a line.

* Allow the display to be controlled using user inputs from an SP/2 keyboard and use memory to store those inputs. By using the W, S, A, D keys, the user can specify which direction they would like the pixel to move, effectively drawing a line as it moves in that direction.

* Space bar will be used to clear the screen while the pixel remains at the coordinates it was last at.

* Additional functionality is included by allowing the user to change colors of their pixel with the R, B, G keys.

## VGA
A 640 x 480 VGA monitor acts as a grid of pixels that are independently set to triplet values of three fundamental colors: red, green, and blue, where each color intensity is represented by a 10-bit value. The first pixel activated is at the top-left, where x = 0 and y = 0, and then the monitor moves from left to right across the screen activating each pixel serially. When x = 640, it then moves to back to x = 0 and down a row, y = 1. It continues that pattern until the entire display has been activated.

We referenced the Instructables project ["Snakes" on an FPGA](http://www.instructables.com/id/Snake-on-an-FPGA-Verilog/) as a reference to interface with our VGA monitor. 


## SRAM

The VGA monitor and adapter do not have built-in memory, therefore the data to activate pixels on the screen will not be stored. To achieve a stable image, we used a SRAM to write and update this information and continuously send it back to the VGA monitor.

## Keyboard
 
## Conclusion

## Resources

* VGA controller module from ["Snake" on an FPGA](http://www.instructables.com/id/Snake-on-an-FPGA-Verilog/) by Daniel Lovegrove, Ian Sweetland, Kristjan Jacobson, and Roberto Alves