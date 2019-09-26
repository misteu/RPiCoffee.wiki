The inputs / outputs are layed out like in the picture below.

**Pay attention to the polarity of the +5V power supply, because I did not include any security circuits to prevent wrong polarity!**

The eight optocouplers are controlled with the Raspberry Pi. So you basically you connect all the outputs of your RPI you want to use to the inputs 1 to 8. For each optocoupler there are two output pins (I annotated them with a screenshot of my circuit diagram). There you connect the coffee machine’s switches you want to override. 

As you can see from the little screenshots, there is a photodiode inside of the each optocoupler. So you have to connect the higher potential of the switch to pin 4 and the lower one to pin 3 in order to override the switch when the optocoupler or the associated RPI output is active. 
I connected the switches I wanted to use and tried to set the raspberry output via console. If nothing happened, I had to flip the connectors. Do NOT flip the optocoupler IC 😉 

**Again: Pay attention to the polarity of the +5V power supply, because I did not include any security circuits to prevent wrong polarity!** <-- I marked the +5V pin with a yellow marker to prevent accidentally flipping polarity.

![](https://raw.githubusercontent.com/misteu/RPiCoffee/master/docs/images/PCB_annotated.jpg)