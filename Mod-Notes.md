# Kerbal Konstructs

### Multiple Runways at a Base

* You only need to define one runway per base as the runway location.
* Make sure the path between your runways and the Terminal location is easy to drive to on the ground and can fit aircraft of a variety of sizes.

### Facilities 

* At a minimum you should define a facility for refueling at each base location
* All other Kerbal Konstructs facilities are optional
* If you don't like playing with waypoints visible during missions you should place a distinctive KK static near to where the terminal location is defined. This way you will have a visual clue to where the location is.

### Additional Statics
There are lots of mods that provide Kerbal Konstructs statics for use in base creation. Even mods that are designed to be only for stock Kerbin can be used. The following are examples of the mods I use for statics only. 

- Kerbinside Remastered - You need to delete the Example Bases folder. Then you can build with the remaining statics.
- Omega's Stockalike Structures: No Textures Required - Use as is
- Ordinary Konstruction Co. - Delete the Bases folder.
- Kerbinside Core (from CKAN) - This is just a collection of the statics from the older Kerbinside mod. No bases are included.

# A Word About Life Support Mods
I am a big fan of using life support mods in my career games for space travel missions, however for GAP style flights on the home world it can present a problem. If you use a life support mod that enforces spawned Kerbals to consume resources even if they are on the Home World then you should note of the following. 

**Kerbals that are spawned on the map for missions have no resources with them and they will perish after the Life Support mod determines that the starving Kerbal dies.**

This will cause any contract the Kerbals are associated with to fail. If your game experiences this, you will need to quickly complete any mission with a Kerbal spawned on the map or at least get that individual on a vessel with access to life support, before the starvation death occurs. 

An exception to this is the **USI Life Support** mod. This mod does not enforce Life Support on the home world up to an altitude of 25 km. Spawned Kerbals seem to have figured out how to pop down to the local market and stock up on snacks all on their own.    

# Additional Flight Related Mods
## Adding Your Runway Information to Other Mods 

The first thing you need to do is place a way-point at each end of the runway int the centre or it as shown in the picture.

<img width="1565" height="431" alt="Runways" src="https://github.com/user-attachments/assets/1a66e391-7bc2-4f3b-8ab2-da08f38f613b" />

It data from the way-points can then be used to create Module Manger patches for fight guidance mods. The waypoint data is as follows

### KSC Runway 27
* LAT: -0.0502662017742282
* LON: -74.4895975546071
* Heading: 270
* Altitude: 68.9365570971277
* Glideslope: 3

### KSC Runway 09
* LAT: -0.0485669398842699
* LON: -74.7274874821721
* Heading: 90
* Altitude: 69.3240343627986
* Glideslope: 3
 
## MechJeb2

For mechjeb2 the way-point data can be used to create a Module Manger patch for each runway. 

Runway 09 starts at the 09 way-point and ends at the 27 way-point
Runway 27 starts at the 27 way-point and ends at the 09 way-point
The touchdown point for large runways is generally set at 100. For shorter runways 60 or 50. 

The final result can be a patch file that allows you to auto land at either of the runways.

    
Click to download [MM patch for Mechjeb2 LandingSites,txt](https://github.com/user-attachments/files/31870271/MM.patch.for.Mechjeb2.LandingSites.txt)


## Kramax Autopilot Continued

I am particularly fond to this mod and I use it in all of my GAP related configurations. It is slightly more complex to set up however.

Firstly you will need to use a piece of python code that was written by Scott Stone in 2018 and posted on the Kerbal Forums. I still use an old python 2.7 install to run it. Essentially you plug the information from the way-point into it and if generates a flight plan that starts at 12000 meters until touchdown. Very useful for landing space planes. 

The command line calls look like this;  

`python fpgen.py -p="Kerbin" -r="600" --name="KSC ILS 27" --description=by"Kerbin Space Center Airport" --latitude="-0.0502662017742282" --longitude="-74.4895975546071" --heading="270" -a="68" -g="3" -d`

`python fpgen.py -p="Kerbin" -r="600" --name="KSC ILS 09" --description="Kerbin Space Center Airport" --latitude="-0.0485669398842699" --longitude="-74.7274874821721" --heading="90" -a="69" -g="3" -d`

You can get full details of available features by using `python fpgen.py -h`

The output of the command line will generate lot of information you only need to copy the flight plan elements to make a patch file. 

Click to download [MM patch for KramaxAutoPilot.txt](https://github.com/user-attachments/files/31870483/MM.patch.for.KramaxAutoPilot.txt)

This file contains the fpgen.py script [fpgen.zip](https://github.com/user-attachments/files/31870491/fpgen.zip)


     
