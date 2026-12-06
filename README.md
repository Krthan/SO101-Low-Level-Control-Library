# SO101-Low-Level-Control-Library
This Library is developed for people who want Low Level Control over the SO101 Serial Motors without LeRobot overhead. This will mainly be a .md repo with code examples with some concepts related to the SO101 motor control. This is still under development. The repo will be updated as and when major chunks of the library get created. The library will be made using the Waveshare's Python SDK Package

## Reason for creating this
I decided to create this repo when I struggled to find proper documentations and datasheet for the servo STS3215 motor. Moreover, the datasheet was not translated in English and had very limited information/Documentation. The Python SDK has a load of information but reading it for first-timers can be cumbersome. I believe, having a low-level control and understanding which I aim to do through this repo will give you a better appreciation for the system as a whole you will build.

## Basics: Which Motor and Why for an SO101?
### 7.4V Motor
I've you are following the original SO101 github repo or buying a kit, you will most primarily be working with the 7.4V motor (do check this with this reseller or website you are buying at). This is its voltage rating. This motor is also rated at 19.5 kg.cm. This means it can hold a maximum weight of 19.5kg at 1cm (maximum stall torque) as stated by the manufacturer. However, we do not want to push these motors to its absolute limit and want to keep them at their safe torque limits (30-50% of stall torque).

At this rating, commonly 7.4V motor, you have 2 brands 'Feetech'(STS3215) and 'Waveshare'(ST3215) which sell the exact same motor with different nomenlature. This motor is cheaper and good for getting started. Community users report a maximum of 400g of lifting capacity with these motors on SO101

### 12V Motor
Both the brands also sell their bigger motor (in terms of rating), the 12V rated 30kg.cm motor. These are slightly expensive than their 7.4V variants with a higher stalling torque, which can be used for manipulating slightly heavier objects, with a payload capacity of around 700g

Note: If you buy the leader+follower kit you don't have to worry about the motors but it is however good to know the limits of what you'll recieve

**TLDR:** It doesn't matter which brand as they are just different brands making the same motor, but knowing the rating of your motors matter 

## Basics: Motor Description (Registers)
Each STS3215 12V motor has registers which can help customize the motor's working. These are lowest level of control you can get to and is supported by Waveshare's SDK. Below, is the map for each of registers (address), it possible values and a description

| Name | Address | Values | Description |
|---|---|---|---|
| 1M Baudrate | 0 | 0 (Enabled); 1 (Disabled) | This register is used to enable the baud rate for the communication|
| 500000 Baudrate | 1 | 0 (Enabled); 1 (Disabled) | This register is used to enable the baud rate for the communication|
| 250000 Baudrate | 2 | 0 (Enabled); 1 (Disabled) | This register is used to enable the baud rate for the communication|
| 128000 Baudrate | 3 | 0 (Enabled); 1 (Disabled) | This register is used to enable the baud rate for the communication|
| 115200 Baudrate | 4 | 0 (Enabled); 1 (Disabled) | This register is used to enable the baud rate for the communication|
| 76800 Baudrate | 5 | 0 (Enabled); 1 (Disabled) | This register is used to enable the baud rate for the communication|
| 57600 Baudrate | 6 | 0 (Enabled); 1 (Disabled) | This register is used to enable the baud rate for the communication|
| 38400 Baudrate | 7 | 0 (Enabled); 1 (Disabled) | This register is used to enable the baud rate for the communication|
| EEPROM Registers |
| Lower Bits of Model Info| 4 |(Read only gives you model number's lower bits - Little Endian)| Gives model number|
| Higher Bits of Model Info| 4| (Read only gives you model number's higher bits - Little Endian)| Gives model number|
| ID |5| 1 - 253 | Used to identify the motor when daisy-chained |
| Baudrate |6| | Set Baudrate for communication |
| Minimum Angle limit - Lower Bits | 9 | | Describes the minimum angle limit in encoder ticks (LSB)|
| Minimum Angle limit - Higher Bits | 10 | | Describes the minimum angle limit in encoder ticks (MSB)|
| Max. Angle limit - Lower Bits | 11 | | Describes the max angle limit in encoder ticks (LSB)|
| Max. Angle limit - Higher Bits | 12 | | Describes the max angle limit in encoder ticks (MSB)|
| CW Dead | 26 | |  |
| CCW Dead | 27 | |  |
| Offset - Lower Bits | 31 | | Describes the homing offset set from the absolute encoder ticks (LSB) |
| Offset - Higher Bits | 32 | | Describes the homing offset set from the absolute encoder ticks (MSB) |
| Mode | 33 | 0 - Position Mode (Default); 1 - Constant Speed (Wheel); 2 - PWM (open-loop); 3 - Step Servo | Describes the Operating Mode of the Motor |
| SRAM Registers |
| Torque Enabling | 40 |0 (Torque is not active - can rotate motor freely); 1 (Torque is active - motor will resist change) | This register is an important one; It decides whether a motor should hold its position or be free to move|



