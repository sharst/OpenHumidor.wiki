If you have built the sensor board yourself or you want to update the firmware, you need a programming device. 
Luckily, you can easily build one yourself using an Arduino Nano, two capacitors and six pieces of jumper wire with female connectors:

## Step 1: Hardware
1.) Solder one end of the jumper wires to arduino pins 5V, GND, D10, D11, D12, D13, leaving the female connectors on the other side. 

2.) Plug the jumper wires on the ICSP socket of one of your sensors. Pay attention to the sketch and table relating to which wires go where. Wrap some adhesive tape around to fix the connectors in place even if you remove the cable. Now you can easily attach your programmer to any of the sensor PCBs. 

![Closeup of ICSP pins](https://github.com/sharst/OpenHumidor/blob/master/OH-ICSP-description.png)

| Arduino Pin   | ICSP Pin      | 
| ------------- |-------------|
| +5V           | +5V |
| GND     | GND      |
| D10 | RESET      | 
| D11 | MOSI      | 
| D12 | MISO      | 
| D13 | SCK      | 

3.) Additionally solder two capacitors to the Arduino (I've used 100uF Elkos because I had them lying around):
GND |-  +| 5V
RST |-  +| 5V

## Step 2: Prepare the programmer
1.) Download and install the [Arduino IDE](https://www.arduino.cc/en/Main/Software), if you haven't done so.

2.) Open the IDE, choose in Tools -> Board --> "Arduino Nano w/ ATMega328"

3.) In Tools --> Programmer choose "AVR ISP"

4.) Choose File --> Examples --> ArduinoISP

5.) Upload the file by pressing the right arrow or by choosing File --> Upload

6.) Congratulations, you are ready to use your programmer to flash firmware to your sensor boards!