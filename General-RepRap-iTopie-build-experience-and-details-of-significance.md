I've assembled some highlights of the details that worked in this build.  iTopie design and docs are a few years old now and there have been changes.  Possibly, one would choose to make a CoreXY these days but for a first build and introduction, I took a more conservative approach.  I'm glad I did.  There is lots of reference material out there for this kind of build and for a newbie, there is enough to learn already in the basics.

So, first order of business was the electronics.  The attraction to the RAMPS board is the community and the breakdown of the component parts.  Most are open source and you can mix and match.  Also, a big plus is the option to replace a burnt driver board without replacing the whole board (or getting into surface mount soldering).  With that, I'd chosen the Arduino DUE with a SMART RAMPS board [SMART RAMPS](https://reprap.org/wiki/SMART_RAMPS).  NOTE: The DUE board was working fine until I'd bricked it by messing with Marlin configs for Serial ports.  Had MEGA 2560's on hand and switched to using that with this board.  With some code adjustments, it works just fine, totally compatible: SMART RAMPS with either DUE or MEGA 2560 (the code is in Marlin/bugfix-2.0.x branch now, and this Marlin/iTopie400+ branch).

There are mods for using TMC2209 drivers in UART mode.  There are mods for using 24V system on SMART RAMPS with Arduino Due (or Mega 2560).  These mods are covered extensively but I'll show the net results here.

1) (for TMC2209 UART mode) You need to get the HI/LO signal on the MS1/MS2 pins of each of four driver board plugs. After making errors etc, I ended up with some scratched out traces and jumper wires (one needed, other is a fix for something that should not be scratched out) [Ref](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/SMART_RAMPS_1-4-1_SCH_I2C+Markups.jpg?raw=true)

2) For Arduino boards (some clones, this isn't needed) you need to step down the 24V supply to something more like 7-9V.  I used a buck converter for this but note on SMART RAMPS, there is a jumper labeled AM-VIN.  This is a nice point to add the step down, you unsolder the jumper pins, in the pic below, you see I'd added a bent jumper pin to the back-side in the same place, then made a dupont connector to the buck converter.  The ground pin for the buck converter is connected round to the ground pin for the stepper block on the topside.

![MK1/2 and Power mods](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/SMART_RAMPS_JMPR4PWR.JPG) 

3) This is an optional mod to the DUE (or MEGA 2560) - remove the power plug as its height prevents the SMART RAMPS board from seating fully.  It isn't necessary but I didn't like it like this.  Also you see another one of those bent connectors, here on a DUE this is hardware SPI.  I had intended to use that rather than software SPI but, with my switch to MEGA 2560, the SMART RAMPS is already wired to the hardware SPI pins (it was something that was changed by Arduino on the DUE ... why?  Good question!)

3.1) For sake of completeness, I'd also mention some other mods on the DUE/MEGA2560 board.  I don't show the details here because it can vary on which board, clone or not etc.  Research it for your specific board if it isn't obvious on the board.  a) Disconnect the power supply from USB cable to board -- this is so that off is off on your printer.  b) Add a capacitor or break a trace on the board from the USB chip to the reset line -- I've yet to do this but plan to, again, as for a) details vary.  This is desirable because say, you are printing from SD card, but you want to connect for more diagnostics, the darn thing will reset on you if it isn't already connected.  Also, if your connected computer restarts etc.  The display panel has a reset button so USB reset isn't really needed or desirable in a 'production' printer.

![DUE (or MEGA 2560) modw](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/DUE_mod_SPI_PWR.JPG)

4) Replace the poly fuses on the SMART RAMPS board - they are rated for 16V only and can't be used in 24V system.  I'd changed them by hacking some standard connectors, soldering them in, and then wrapping them in Kapton tape.  Then, using standard auto fuses, that is very clean and simple.  Note: I'd tried using a 7.5A fuse for the bed and that blew quickly.  You still need 10A, despite the voltage increase.

![Polyfuse mod](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/SMART_RAMPS_PLYFUSE.JPG)

And that is it for mods on this board.  Also note: The MOSFETS ([ref](https://github.com/kpishere/RepRap-iTopie/raw/dev/docs/reference/irlb8743pbf.pdf)) are the right ones for using at 3.3V logic level (some aren't) and they certainly work fine with a MEGA 2560 which runs at 5V logic level.

That is it for board mods!

The rest is cabling.

Here is a shot of the Serial (S1) bus for the TMC drivers.  The cable has a 1KOhm resistor on the TX pin from the Arduino and the RX and TX are joined to one wire after that.

![S1 Bus for TMC2209 UART mode](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/TMC_S1_BUS.JPG)

There are some pin adjustments to make on BigtreeTech's TMC2209 driver boards, to make clearance room for the capacitors that are on the SMART RAMPS board and, in the end, to be sure that signals aren't crossed for the traditional MS3 pin but in this case the UART pin.

![Cut DIAG and TST pins for room](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/TMC_CUTDIAG.JPG)

NOTE: Depending upon how you adjust the SMART RAMPS board's wiring, you may/may-not want to cut this pin here.  I did here because in the end, I found it easier than messing with the traces on the board more, I'd already made a mistake and had to fix it.

![Cut PDN pin for UART](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/TMC_CUTUART.JPG)

Then, moving on to the hot end.  Assembled as delivered.  Good enough to use as it is and the wires were all a convenient length.  This was great as I'd underestimated the scrap wire I'd had around.

![Hot end assembled as delivered](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/HOTENDBLD.JPG)

And a first print with all bits hanging out.  Boy what a pain it was to level this!

![First print](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/ITOPIE_FIRSTPRINT.JPG)

Check out the ghetto spool holder.  Got to be real attentive with this as when it homes to MAX position, you must remove it else it all binds. Not recommended but all apart of the self-replication experience! (A nicer moded one is in this repo.  Moded for the extra bearings that are in the hot end kit.)

![Ghetto spool holder](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/FLMNT_HLDR_GHETTO.JPG)

With the display case made, then the electrics case is needed as it is only a matter of time before ZAP!

Making the case here, you can see how bed level is barely good enough.

![Bed level for case print](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/BEDLVL_GDENUF.JPG)

And with the case in place and populated, it seemed big when I'd started but here you can see, it is just big enough.  Also note the fan hole, a 40mm fan is on order to go there and yes, it needs it.  With out it, the power supply is quite warm and I did have a print with lots of retractions quit -- I suspect the driver overheated.  For a simple print, like the case, I'd had that run over 14 hours and there were no overheat issues (it was all out of the case at that point naturally).

![Populated case](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/ELEC_IN_CASE.JPG)

And final assembly.  Note you can see the Z-probe mount here, it is an add on to what was there already and is in this repo.  Nothing fancy, just to get you going.  Any yes, I've already got the spooler arm installed and it works well.  Note that I did drill a hole in that and fastened it to the top of the printer.  It did clip on well without the screw but it would come off if pulled over so, yeah, don't want that.

![Final assembly](https://github.com/kpishere/RepRap-iTopie/blob/dev/docs/build%20pictures/ELEC_COMPLETE.JPG)
