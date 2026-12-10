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
Each STS3215 12V motor has registers which can help customize the motor's working. These are lowest level of control you can get to and is supported by Waveshare's SDK. Below, the register map for the STS3215 motors are given in under `assets/ST3215 memory register map-EN.xls`. It is given for 7.4V motor but it follows for the 12V variant as well. 

## Monitoring and Logging
While low-level logging gives us freedom to customize each motor to our liking, it comes at a cost. For this I have a functionality to monitor the servo states:
- Position
- Speed
- Voltage
- Current
- Temperature
- Load

The Waveshare's SDK only provides api to read the position, position along with speed. You can read the other states by reading the registers at each servos. Reading the states for all servos came out to be 20-25ms (4-5ms per servo), I've optimized this through block-reading the registers and performing the conversions using the `protocol_packet_handler.readTxRx` from the SDK. The states hold (almost) contiguous memory addresses from `56-70`, which makes block-reading possible and a faster rate (x4 times faster) 5.5-7ms (~1ms per sevo). Previously, my streaming rate was capped at 20 Hz which is now improved to 50 Hz without drop in losses. A further improvement would be to read all the servos in a single 'GroupRead' which will optimize the time taken much further. With that being said, 50Hz is enough to use a gui to create a dashboard of the servo states. 

## Servo Driver (On Top of SDK)
The servo driver module that I've written has a few basic functionalities:
- Joint Angles to Encoder ticks vice versa
- Set and Get Servo Positions
- Relax Servo Torque
- Go 2 Home
- Go 2 Zero positions

I use the calibration file produced by the Lerobot Calibration sequence to cap my servo limits. Feel free to use your own calibration file

### Set and Get Servo Positions
Getting the Servo postions `get_servo_position` of a specififed ID and then setting `set_sevo_position` the positions to its target with a tolerance of 5 ticks and 15 seconds time limit
### Joint Angles to Encoder Ticks (vice versa)
When we read the positions either through `packetHandler.ReadPos` or register read, we read the positions of the motor taking into account of the homing offset (which is set during the calibration). This is done, such that the SO101's arm at all 0.0 rad joitnt angles read 2047 ticks. Hence, to convert our joint angles from radians to encoder ticks and vice versa, we use the formula

```math
\text{ticks} = \text{int}\left(2047 + \frac{\text{joint\_angles\_in\_degrees} \times 2047}{180}\right)
```

```math
\text{joint\_angles\_in\_degrees} = \frac{(\text{ticks} - 2047) \times 180}{2047}
```

### Relax Servo Torque
During the position control mode, when we set the servo positions, the servos are designed to hold this position by default. So the servos resist external torques that change the servo's positions. However, we may not want this functionality when the task requires the ability to move the robot freely or when we want to switch off the robot safely. This method currently relaxes the servos by the id.

### Go 2 Home
I've set the Home position to be the crouched position of the SO101. This position is set when you're done working with the robot. Each motor is sequentially set to its position in the reverse order from the wrist to base and then relaxed

### Go 2 Zero
The Zero Position is LeRobot's Zero Position (inverted L shaped). It holds its position

## Basic Classical Control of SO101

## Modern Control of SO101

## Machine Learning Control of SO101








