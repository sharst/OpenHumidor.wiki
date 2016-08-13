OpenHumidor uses a simple protocol to transfer information from a sensor to a receiver and the other way round. In normal use, the receiving board is always listening to incoming messages. Every few minutes, the sensor will wake up and send a message to the receiver. It will then go to listening mode and wait a few seconds for an answer. If it receives an answer or a timeout occurs, the sensor will power down again.

If you're using the OpenHumidor board as a receiver, it will simply output the sensors' messages on the UART. If you want to respond to a message, you will first have to send the address of the recipient device to the UART, followed by the full base message. Once you have sent the 5-byte device address to the receiver board, it will go into transmitting mode and consequently transmit the 18-byte-long message that you transmit to the UART.

All 2-byte values are MSB unsigned integers.

###Sensor --> Base

<table>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
    <td>11</td>
    <td>12</td>
    <td>13</td>
    <td>14</td>
    <td>15</td>
    <td>16</td>
    <td>17</td>
  </tr>
  <tr>
    <td>0xCA</td>
    <td>0x55</td>
    <td colspan="5"> Module Address</td>
    <td>Device Flags</td>
    <td>Error Flags</td>
    <td colspan="2">Temperature</td>
    <td colspan="2">Humidity</td>
    <td colspan="2">Supply voltage</td>
    <td>Signal Quality</td>
    <td colspan="2">Message ID</td>
  </tr>
</table>

Explanation: 
* 0-1: The first two bytes are always the same start bytes. 
* 2-7: The address of the module that is sending this message (i.e. the reply-to-address)
* 8: Device flags, showing which devices are currently connected to this sensor (currently not in use)
* 9: Error flags, bit field with error codes from DHT22 sensor et al (see below)
* 10-11: Humidity, coded as a 2byte MSB integer; eg. 0x1C 0x35 --> 7221 --> 72.21 %
* 12-13: Temperature, coded as a 2byte MSB integer; same as above
* 14-15: Supply voltage, coded as a 2byte MSB integer; 3467 --> 3.467V
* 16: Signal quality, from 0-255. Shows how often the NRF24L01 has attempted to send the message before it got through
* 17-18: An increasing message ID. The receiver responds with the same message ID. Can be used to see if messages have been lost.


###Base --> Sensor

<table>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
    <td>11</td>
    <td>12</td>
    <td>13</td>
    <td>14</td>
    <td>15</td>
    <td>16</td>
    <td>17</td>
  </tr>
  <tr>
    <td>0xCA</td>
    <td>0x55</td>
    <td>Device flags</td>
    <td>Open Humidifier</td>
    <td>Start Fan</td>
    <td colspan="2">Pause duration</td>
    <td colspan="2">Message ID</td>
    <td colspan="9">0xFF (ignored)</td>
  </tr>
</table>

Explanation: 
* 0-1: The first two bytes are always the same start bytes. 
* 2: Set device flags (currently not used) used to tell the sensor which devices are attached to it
* 3: Tell the sensor how much to open the humidifier (if attached)
* 4: Tell the sensor whether to start the fan (0=OFF, 255=ON)
* 5-6: How much time the sensor should go to sleep for before sending the next message, coded as a 2byte MSB integer. If the message gets lost, the sensor will sleep as long as the last time it went to sleep.
* 7-8: Message ID; should be the same as in the preceding sensor message.
* 9-17: Nothing.

### Errorflags byte in sensor message
This is basically a representation of the different errors the DHT22 library can throw. Only RECEIVED_NOTHING is new: It means that after sending the last message, the sensor did not receive a response.

<table>
  <tr>
    <td><b>bit</b></td>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td><b>meaning</b></td>
    <td>DHT_TOO_QUICK</td>
    <td>DHT_CHECKSUM</td>
    <td>DHT_DATA_TIMEOUT</td>
    <td>DHT_SYNC_TIMEOUT</td>
    <td>DHT_ACK_TOO_LONG</td>
    <td>DHT_NOT_PRESENT</td>
    <td>DHT_BUS_HUNG</td>
    <td>RECEIVED_NOTHING</td>
  </tr>
</table>