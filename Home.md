Welcome to the DS3232RTC_setBBSQW wiki!

I'm using this lib for a 'zero-power' arduino project, utilizing the alarm interrupt capability of the DS3231.

The (barebones) Arduino is running from a big battery, whereas the DS3231 is running solely on a coin cell battery.

The DS3231 alarm interrupt (SQW going from high to low) is triggering a mosfet stage to poweron the dc-dc converter and by that the arduino, which is then doing it's job. When done, the arduino talks to the DS3231 via i2c and set's it up for the next alarm interrupt in a predefined time. 

Then, after clearing the alarm flag in the DS3231, the mosfet stage turns off, powering off the dc-dc converter and in turn the arduino, resulting in 'zero-power' usage from the big battery.

Depending on environmental conditions, parts choice, ..., the DS3231 schould run for approx. 2000 hours or 5 years, 150mA usable capacity assumed.
  
note: with an ftdi connected to arduino and PC, current draw from 
      cr2032 may be ~90 or higher... current measurements were taken 
      with ftdi disconnected from PC



setBBSQW function added, see https://forum.arduino.cc/t/ds3231-rtc-no-interrupts-on-battery-zs-042-module/527951/11

circuit from: https://forum.arduino.cc/t/switching-power-with-a-ds3231-rtc-module/687050/4

big THX to 
 - [ShermanP](https://forum.arduino.cc/u/shermanp)
 - [Riva](https://forum.arduino.cc/u/riva) 
 - [jremington](https://forum.arduino.cc/u/jremington)
 - [sirDragonHeart](https://forum.arduino.cc/u/sirdragonheart) 



for 'zero-power' arduino:

  - circuit kinda like in DS3231 Switching power mos-mos.jpg
  - using stripped down DS3231 module: eeprom, pullups, diode, led removed
  - omitted: ds3231 VCC - arduino GPIO (for powering ds3231)
  - with mosfet stage off: ~2uA from cr2032, on: ~5uA
  - n-ch mosfet: bs170, 1MO resistor from 3vBatt Gate - SQW Source
  - p-ch mosfet: TSM480P06, 1MOhm resistor Gate - Source
  - 10k pullups to SCA/SCL to 3v3 arduino 
  - action led: p-ch mosfet drain - led - res - gnd
  - mosfet stage force on button: gnd - button - n-ch mosfet source

demo code: [alarm-interrupt-mosfet-stage.ino](https://github.com/glitterkitty/DS3232RTC_setBBSQW/blob/master/examples/alarm-interrupt-mosfet-stage/alarm-interrupt-mosfet-stage.ino)

schematic: [here](https://github.com/glitterkitty/DS3232RTC_setBBSQW/wiki/Schematic)
