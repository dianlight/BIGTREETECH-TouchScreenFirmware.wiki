# Welcome to the BIGTREETECH-TouchScreenFirmware wiki! (dianlight fork!)


This is the continuation of the work based on I will insert in my TFT35-V1.2 firmware ability.   

## Mod planned and status:

3. :white_check_mark: **Marlin Firmware 2.0.x Autoconfig and USB Print Support:* _Branch:_ autoconfig@dianlight/BIGTREETECH-TFT35-V1.2 

For many functionalities, it is necessary that the Firmware has particular settings in the compilation. To keep the two configurations synchronized, you can enter the reference to Marlin's Configuration.h and Configuration_adv.h and "translate" the configurations automatically.
It may also be interesting to enter the firmware check (M115) at the start of the serial line.

- [X] ![progress](http://progressed.io/bar/100 "progress") Marlin Firmware config integration
  - [X] ![progress](http://progressed.io/bar/100 "progress") Config TIPS based on firmware config
- [X] ![progress](http://progressed.io/bar/100 "progress") M115 startup check
  - [X] New Icon
  - [X] ![progress](http://progressed.io/bar/100 "progress") Support for EXTENDED_CAPABILITIES_REPORT 
  - [X] ![progress](http://progressed.io/bar/100 "progress") QRCode for error details
- [X] ![progress](http://progressed.io/bar/100 "progress") M105 / M155 switch based on AUTO_REPORT_TEMPERATURES startup check
- [x] BabyStep configuration
- [x] QRcode integration
- [ ] ![progress](http://progressed.io/bar/0 "progress") Migrate to dianlight/BIGTREETECH-TouchScreenFirmware repository
  - [ ] Code cleanup for pull request

Add the ability to display printing status il the printer is printing from the other serial. 

**Background**: I have an SKR v1.3 with two serial, so I able to print from USB with TFT35 online on the second serial.

### **NOTE**: To try it you need a custom Marlin firmware. Please, see my Marlin branch ( [/dianlight/Marlin](/dianlight/Marlin)).

- [ ] ![progress](http://progressed.io/bar/80 "progress") Marlin Firmware integration / adapter ( beta ) 
  - [ ] ![progress](http://progressed.io/bar/80 "progress") Monitor printer status. 
  - [X] Find a way to identify printing from other serial. 
- [X] Issue#2 "Compile with NOZZLE_PARK"
- [X] Issue#2 "Compile with BABYSTEP"
- [ ] Rename driver to generic BIGTREETECH-TouchScreen
- [ ] Code cleanup for pull request


***
4. :white_check_mark: **More command:** _Branch:_ <missing>

New useful function on TFT35 menu. ( Alternative to Marlin Menu integration )

- [ ] More Main Menu section
  - [ ] ![progress](http://progressed.io/bar/0 "progress") More Function Menu
  - [ ] New Icons

- [ ] PLA and ABS Preheat
  - [ ] ![progress](http://progressed.io/bar/0 "progress") New Preheat Menu
  - [ ] New Icons

- [ ] Manual Leveling 
  - [ ] ![progress](http://progressed.io/bar/0 "progress") New Wizard ( follow G28 S0/1/2 M500 instructions )
  - [ ] New Icons

- [ ] Filament Load/Unload command
  - [ ] ![progress](http://progressed.io/bar/0 "progress") New Change Filament Menu
  - [ ] New Icons

***
5. :white_check_mark: **Display status bar:** _Branch:_ <missing>

Modify the LCD layout to display a little status bar on top or on the bottom with useful information like x,y,z position, temp ( e0, e1, bed ), busy_indicator 

- [ ] New graphics engine (littlevgl?)
 - [ ] Mini-Icon management and reosurce. ( 24x24 ? ) 
 - [ ] Define the layout and rearrange the global UI space. (UP or DOWN?) 
 - [ ] Define the font for status bar. ( it seems that the bootloader font and size can be the right choose ).
 - [ ] Use status-bar to display busy status ( icon or color ? )
 - [ ] Add indicator from priority list:
  - [ ] E1, E2 temp
  - [ ] Bed temp
  - [ ] X,Y,Z position
  - [ ] Print %
  - [ ] Print time

***
6. :white_check_mark: **Printing UI rework:** _Branch:_ <missing>

Rework on UI for printing. I don't like it I want more information on display. 

- [ ] New graphics engine (littlevgl?) 
 - [ ] Define the layout and rearrange the UI space.
 - [ ] Add indicator from priority list:
  - [ ] E1, E2 temp
  - [ ] Bed temp
  - [ ] X,Y,Z position
  - [ ] Print %
  - [ ] Print time
  - [ ] estimated time to finish
   
***
7. :white_check_mark: **Marlin menu display/switch:** _Branch:_ <missing>

Add to display/switch from TFT Menu to Marlin menu (based on new TFT24 emulation?!?). 

- [ ] External_ui extension to support Marlin menu hook.
  - [ ] Marlin Menu rendered engine
- [ ] New Icon/Menu for the switch.

***
8. :white_check_mark: **File Browser UI rework:** _Branch:_ <missing>

The actual FS browser is very minimal.  

- [ ] New UI. ( more file, smaller icons )
- [ ] File function ( delete / rename / move )
- [ ] Gcode view icon ( if I have memory! )
- [ ] Gcode preview

***

## Mod merged to upstream:

- Official Firmware 2.1.13

  :white_check_mark: ![progress](http://progressed.io/bar/100 "progress") **Board SD support:** _Branch:_ 
board_sd_support - **!Need Test!** [ Merged on 1.2.12 ] 

  Add the ability to print from SD onboard if exists ( GCode command M2* )

  - [X] ![progress](http://progressed.io/bar/100 "progress") Add icon in Print.c to switch from Board SD and TFT SD view. 
    - [X] draw 2 new icon. 
  - [X] ![progress](http://progressed.io/bar/100 "progress") Add GCode two-way command engine
  - [X] ![progress](http://progressed.io/bar/100 "progress") Extend fs print view with the result from M20 ( list SD files ) 
    - ~~Add M33  LONG_FILENAME_HOST_SUPPORT.~~  [Feature removed]
  - [X] ![progress](http://progressed.io/bar/100 "progress") New PrintingSD Menu ( or extend existing ) to display print status ( M27 ). Triggered from M27 in printing with a command for stop/start/pause based on M2* commands.
    - [X] Add support for target temperature.
    - [X] Multi extruder support
    - ~~Progress bar on loading GCode~~ ( Not possible. Serial don't give informations )
    - [X] Pause/Resume support
    - ~~Powerlost support~~ (Already in Marlin)
  - [X] ![progress](http://progressed.io/bar/100 "progress") Remerge upstream 






