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

Place the parts and wiring the necesary components using F.Cu. Then draw the border using Edge.Cuts (Size it 50mm x 50mm, recommended).

Tip - Use x to wire the components


<img width="612" height="622" alt="Screenshot 2026-12-20 165636" src="https://github.com/user-attachments/assets/65d9967e-449c-46ef-94db-6991a7f04de5" />

At this point, we have the physical version of the buzzer and the pins, but our microcontroller is flat! To solve this, click on the link below, 

https://grabcad.com/library/seeed-studio-xiao-esp32c3-1 

Create an account, and then click "Download Files". You'll get a zip folder containing the step folder for the microcontroller. Extract it and head over to the PCB editor.

Click on U1 (the ESP32), press U, and head over to "3D Models", click on the folder icon and look for the step folder. Choose it and you get the physical version of the microcontroller!!! Off to cading!

Export the PCB design from "File" and export it as a step file. We'll use this for cading.

Take a look at the 3D Viewer!


<img width="715" height="598" alt="Screenshot 2026-12-21 154824" src="https://github.com/user-attachments/assets/24c0b3d7-d9b0-4dc3-a3b0-acaf6ebdc854" />



# 3D Modeling

For this, I recommend Onshape, a personal fav. Head over and create new document, then import the step file you just exported.


<img width="389" height="216" alt="Screenshot 2026-12-21 162227" src="https://github.com/user-attachments/assets/0d27e854-a8b5-4c5d-9e2b-c073e8e3946d" />

Create a custom built cube by

- Sketch
- Center Rectangle
- Set dimensions to a square (62mm x 62mm) (Click on a side, press d, set length)
- Extrude by a height of 62mm (cube obviously)
- Shell it with a thickness of 2.5mm on the bottom face

If you don't comprehend what I just said, that's okay!, use the search bar for any unusual terms, simple as that!


<img width="1469" height="838" alt="image" src="https://github.com/user-attachments/assets/3fd48117-73f1-4922-9f56-ea1b2025f4fc" />


Combine the parts together (the PCB design and the custom cube), and align the PCB inside the cube.

<img width="1088" height="800" alt="Screenshot 2026-12-21 162313" src="https://github.com/user-attachments/assets/c16ecefc-5eaf-4896-898f-cc33ea9a64bb" />










