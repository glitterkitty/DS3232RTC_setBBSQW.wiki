Welcome to the DS3232RTC_setBBSQW wiki!

for 'zero-power' arduino:

  - circuit like in DS3231 Switching power mos-mos.jpg
  - when mosfet off: ~2uA from cr2032, when on: ~5uA
  - n-ch mosfet: bs170, 1MO testing, 100KOhm ok 3vBatt Gate - SQW Source
  - p-ch mosfet: TSM480P06, 1MOhm gate-source
  - 10k pullups to SCA/SCL via pin 17 A3, direct to 3v3 arduino possible!
  - action led: p-ch mosfet drain - led - res - gnd
  - mosfet switch override button: gnd - button - n-ch mosfet source

schematic tbd
  
note: with ftdi connected to arduino and PC, current draw from 
      cr2032 may be ~90 or higher... current measurements taken 
      with ftdi disconnected from PC
