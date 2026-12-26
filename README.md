# USS Alabama (BB-60) artwork

Pictures of a 3D model of the battleship USS Alabama, inside and out, rendered in Blender. There are plenty of errors and mistakes here, and this is just my first draft. 

![The whole ship](images/outside_whole.jpg)

## Outside

| | |
|---|---|
| ![Broadside](images/outside_broadside.jpg) Broadside | ![From the air](images/outside_air.jpg) From the air |
| ![Forward turrets](images/outside_foredeck.jpg) Forward 16 inch turrets | ![Gun decks](images/outside_aa.jpg) Gun decks |
| ![40 mm guns](images/outside_quad.jpg) 40 mm guns | ![Fantail](images/outside_fantail.jpg) Fantail |
| ![Turret two](images/outside_turret_two.jpg) 40 mm guns on turret two | ![Turret three](images/outside_turret_three.jpg) 40 mm guns on turret three |
| ![Bow](images/outside_bow.jpg) Bow | ![Stern quarter](images/outside_stern.jpg) Stern quarter |
| ![Bow number](images/outside_bow_number.jpg) Bow number | ![Stern name](images/outside_stern_name.jpg) Stern name |
| ![From the bridge](images/outside_bridge.jpg) From the bridge | ![Crow's nest](images/outside_nest.jpg) Crow's nest, looking forward |
| ![Crow's nest, aft](images/outside_nest_aft.jpg) Crow's nest, looking aft | |

## Inside

| | |
|---|---|
| ![Wardroom](images/inside_wardroom.jpg) Wardroom | ![Passage](images/inside_passage.jpg) Passage |
| ![Crew's mess](images/inside_mess.jpg) Crew's mess | ![Galley](images/inside_galley.jpg) Galley |
| ![Bunks](images/inside_bunks.jpg) Bunks | ![Plotting room](images/inside_plot.jpg) Main battery plotting room |
| ![Rangekeeper](images/inside_keeper.jpg) Rangekeeper | |

## Video

Click the picture to download the video (1080p, 60 frames a second, with sound).

| |
|---|
| [![Building the Battleship](video/building-the-battleship.jpg)](https://github.com/jrothlander/USS-Alabama-Artwork/raw/main/video/building-the-battleship.mp4) Building the Battleship (2:57, 90 MB): the ship drawn, built deck by deck, and taken to sea |

## How accurate is it?

- The layout and deck heights follow the U.S. National Archives plans of the sister ship USS South Dakota (BB-57), plus photographs of the Alabama.
- The bow number follows the ship as displayed in Mobile, Alabama. The lettering of the stern name is a guess.
- The furniture is representative, not copied from the ship.

## AI Usage
Everyone asks about AI usage, so I will explain in detail where I use it. I use it where it makes sense. The way I built this was based on the USS South Dakota (BB-57) blueprints, Alabama's sister ship, and I am reworking it for modifications they made to Alabama, like the fleet admiral's quarters (not yet added). I use AI to help me set up materials, measure spacing, and help me build Python scripts to build tools that allow me to speed things up. I designed a method to draw the footprints for each deck, then have the script render the walls for the room. I also created a script to place duplicate objects such as the stairs/ladder, doors, windows, 20mm, 40mm, and 5" guns. I created the models of a single gun in another file, then ran the scripts to place them. That way I can adjust a single model and refresh it in a dozen places in the ship all at once. AI was a great help in generating these and other tools. But the best use of AI is being able to ask it how to do things I didn't know how to do in Blender, and have it step me through the process. 
