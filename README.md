# ☀️ Soilgation
> This project still has many flaws! :)

![example](https://cdn.discordapp.com/attachments/1487743879158431804/1489279109568659607/Add_a_heading_1.png?ex=69cfd6c1&is=69ce8541&hm=50375e8479d3ef81637a133157811686fa347547a4cc2850857a9462a451ddea&)

## ℹ️ Overview

This project utilizes Arduino components to showcase the potential of automatic soil irrigation for farms. This was built for a diorama used as a project in the Robotronics competition for our school. It uses an IR receiver and a remote to activate the DRY state and will release water out of the water tank.

## 🌟 Awards
- Best Project (Grade 8)
- Best Group Presenters (Grade 8)
- Best Group Presenters (Overall)
- 2nd Best in Innovative Ideas (Overall)

## 🤖 Components Used
> In this project, the soil moisture sensor was not used due to the fact that it uses a IR remote to control the dryness of soil.

- Arduino Uno R3
- I2C LCD
- Relay Module
- 5-12V DC Water Pump
- 9V Battery
- Water Level Sensor
- LED
- Buzzer
- IR Receiver
- IR Remote

## ✅ Usage
> Before pasting this project, get the hex codes of your IR remote through another program as it will be essential for using the code.

Once you have your hex codes, you can proceed to changing the definitions of pins. After that, find  
``` const uint32_t IR_BTN_DRY   = 0xBD42FF00; ``` and change the hex codes to what your remote outputs. Do this for MOIST and WET also.

After connecting everything (including the water pump and 9V battery to your relay module), upload the code and it should work.

Press a button on your IR remote that aligns with the hex code of DRY, MOIST, or WET and it should output to both console and the LCD.
