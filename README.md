# USS Alabama (BB-60) artwork

Pictures of a 3D model of the battleship USS Alabama for a video game. This includes both inside and outside. There are plenty of errors and mistakes here, and this is just my first draft. 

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

Click the picture to download the video (1080p, 60 frames per second, with sound).

| |
|---|
| [![Building the Battleship](video/building-the-battleship.jpg)](https://github.com/jrothlander/USS-Alabama-Artwork/raw/main/video/building-the-battleship.mp4) Building the Battleship (3:12, 93 MB): the ship drawn, built deck by deck, and taken to sea |

## How accurate is it?

- The layout and deck heights follow the U.S. National Archives plans of the sister ship USS South Dakota (BB-57), plus photographs of the Alabama.
- This video is an older version and the decks are laid out flat. In the current version, I corrected this and I will update the video once I am finished.
- The furniture is representative, not copied from the ship.
- There are a few errors in the blueprints and I have corrected detailed those in the docs folder.

## What is wrong?

Apparently the builders strayed a bit from the blueprints. After constructing this based on the USS South Dakota blueprints and then comparing with the real ship in Mobile Bay, there are a number of differences, mostly around the superstructure and bridge area. So what is here does not match. I did compare it to pictures from the 1940s, and it looks like some of the changes were made later. My goal is to set it up based on the original design, not the final one we have today. But I may change my mind or end up with a version of each. I have not decided. I kind of like having the original design, but I like the idea of doing a virtual tour of what we have today.

You will notice differences in the bridge, windows, radar, antennas, etc. due to my design coming from the 1940 South Dakota blueprints. Some of these are errors and some I just need to finish. It looks like they update the radar systems at some point, which I think I have read about before. You will also notice several little mistakes with the ladders and railings. A few are backwards; a few are missing or in the wrong place. I am also missing a few walls in the superstructure, where the blueprints do not align, and I have cutouts of the superstructure decks that do not exist, to allow for the 5" guns to rotate. It's tricky to find the documentation and the details, so I have made do with what I have. I have plenty of pictures, and the actual ship is a short drive from my home. So I will eventually work through the details. 

I am hoping to create an online version where someone can walk through the ship, and it will be accurate. I have created a couple of Windows, Xbox, and Roblox games with walkthroughs and gameplay that allows you to shoot the guns. My goal is to publish the games and walking tour online.   

For the most part, don't take these as truth. But they are reasonable. As an example, the turret designs are hard to work through because of the lack of detail, pictures, etc. The pointer sight stations are not correct and are only approximate estimations. I don't have any pictures of them, and I only have a drawing from the original manual. So I will work through these as I have time. I just want to point out that if you look closely and inspect it, you will find issues. This is just an initial draft or rough draft. I will be making corrections as I have time. 

## The blueprints

![The drawings lined up in 3D](images/blueprint_1_cutaway_and_sections.jpg)

The model is built from the National Archives plans of the sister ship USS South Dakota. See [the blueprints and how they became the model](docs/blueprints.md).

The plan scans have their own mistakes too. See [errors found in the blueprint scans](docs/blueprint-errors.md).

## AI Usage
Everyone asks about AI usage these days, so I will explain in detail where I use it. And no, these are not built by AI. But I do use AI where it makes sense.

The way I built this was based on the USS South Dakota (BB-57) blueprints, Alabama's sister ship, and I am reworking it for modifications they made to Alabama, like the fleet admiral's quarters (not yet added). I use AI to help me set up materials, measure spacing, and help me build Python scripts to build tools that allow me to speed things up. 

But the best use of AI is being able to ask it how to do things I didn't know how to do in Blender and have it step me through the process. When I run into something in Blender I just cannot get to work, I check with AI to see if it can resolve my issue, fix something, or correct part of the drawing. AI is a great tool and really helps me get past roadblocks. But AI can't build something like this. At least not yet. 

### Custom Tools 
I designed a method to draw the footprints for each deck, then have the script render the walls for the room. I also created a script to place duplicate objects such as the stairs/ladder, doors, windows, 20mm, 40mm, and 5" guns. I created the models of a single gun in another file, then ran the scripts to place them. That way I can adjust a single model and refresh it in a dozen places in the ship all at once. AI was a great help in generating the other tools. 
