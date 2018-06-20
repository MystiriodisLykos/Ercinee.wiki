# Components

## Display

The display consists of 200 LEDs arranged into a 20x10 grid where the LEDs in a row have a common positive lead and the LEDs in a column have a common negative lead. Doing this lowers the number of inputs to the display from 200, one for each LED, to 30, 20 for the rows and 10 for the columns. The schematic below shows how all of these LEDs are connected for any size display.

<p align="center"><img src="https://github.com/MystiriodisLykos/Ercinee/blob/master/Schematics/LED_Grid.png" width="60%" /></p>

The default state of this schematic is to have every row input on ground and every column input on high so that no current can flow through the LEDs. Then in order to turn on one LED switch the row the LED is on to high and the column to low so that current can flow through just that LED. Below shows an example of this with a 3x3 display where the LED in the center. Note that with this schematics only one LED can be turned on at a time because when trying to turn on another LED that is not in the same row and column as one that is already on will result in an additional two turning on.

<p align="center"><img src="https://github.com/MystiriodisLykos/Ercinee/blob/master/Schematics/LED_Grid_Small.png" width="60%" /></p>

We then had to figure out how to put this schematic onto a breadboard or in our specific case two breadboards. There are many ways to do this but the way we did it shown below. I think it is pretty efficient and keeps the LEDs very close together when all wired up.

<p align="center"><img src="https://github.com/MystiriodisLykos/Ercinee/blob/master/Breadboard%20diagrams/Display.png" width="60%" /></p>

## Quick Navigation
&emsp;&emsp;&emsp;
[Home](Home) 
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
[About](About)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
[Timeline](Timeline)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
[Future](Future)