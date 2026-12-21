# SIMPLI

Interested in making a Task-ticking timer? See this guide to making a study timer managing my daily tasks, assignments, and events cuz I'm too lazy and can't schedule myself.

# SETTING UP

For starters, use the OPL Kicad Library I added into my repo. It should be a ZIP file (you know with a zipper???), extract it, and move it somewhere safe.

Head onto Kicad (if u don't have it, install it) add this file on the symbol library (specific project library) It should be the SEEED Studio XIAO SERIES Library file in the OPL.


<img width="1501" height="992" alt="image" src="https://github.com/user-attachments/assets/7ae39739-cc8a-44ea-93c3-571633925a34" />


Then go to the Footprint Library and add this, but first...

- select the Seeed Studio Series Library thingy, just itself
- add it to the footprint library (specific project library)
- rename it Seeed_XIAO


<img width="1501" height="996" alt="image" src="https://github.com/user-attachments/assets/73333d3d-8da2-4e0c-9bdd-7bfae9b81f67" />


# SCHEMATIC

Hop onto Kicad cuz this is a PCB design, obviously. You're goin' to need the following:

- XIAO-ESP32-C3-SMD Microcontroller
- OLED as an Conn. Generic 01x04
- Four potential touch sensors as Conn. Generic 01x03 (Reset Time, Increase Time, Decrease Time, Start Time)
- An annoying buzzer

Wire it like so and Voila!

<img width="944" height="620" alt="image" src="https://github.com/user-attachments/assets/5d04c21e-bcd2-4ea1-932f-ca2df4b5deb7" />


Oh yea, make sure to Assign the Footprints like so...


<img width="1028" height="203" alt="image" src="https://github.com/user-attachments/assets/1ed1c33f-0141-45a0-a1a8-51141e0fed26" />

# PCB

Alright now onto the PCB (the easier part)

Place the parts and wiring the necesary components using F.Cu. Then draw the border using Edge.Cuts.

Tip - Use x to wire the components


<img width="612" height="622" alt="Screenshot 2026-12-20 165636" src="https://github.com/user-attachments/assets/65d9967e-449c-46ef-94db-6991a7f04de5" />








