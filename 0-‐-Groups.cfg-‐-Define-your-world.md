# The Group.cfg File 

The groups configuration file is where you define where all the bases are located that you want to fly contracts to. Each base is defined by two waypoints, the Runway and the Terminal. The file is located in the GAPFAS folder and can be edited with any text editor. 

The Runway is the definition of the geographical location of the base. It is typically in the centre of the main runway. 
The Terminal is the specific location at the base site that you must reach with your aircraft to complete the mission parameters of the contract. It typically located in an area of the base that is connected to the runway by flat taxiways that can be used when moving the aircraft into position on the ground. 

<img width="588" height="317" alt="KSC" src="https://github.com/user-attachments/assets/d3ec2d83-fca3-49d6-9b7e-9539b9ac5cf7" /> 

In this example of the Stock KSC You can see the Terminal Waypoint is positioned just in front of the SPH and the Runway Waypoint is in the center of the main runway. There are various variables in the Groups.cfg that need to be populated with the Waypoint information from the two locations above. 

When editing the groups.cfg file, only change the data between these lines; 

`//--Edit below this line-------------------------------------------------------------------------------- `

`//--Edit above this line-------------------------------------------------------------------------------- `

**Please note** that the KSC location on your particular world must always be the first (or 0 ) index of all the variables.

### Names
The full name and the short name the base is known by. You can use any naming convention you like, I prefer full name and the 3 letter IATA Airport Code.  

`siteFullName = ["Kerbin Space Center", "Island Airfield", "Desert Airfield"]`

`siteName = ["KSC", "IAF", "DAF"] `

### Lattitude and Longitude
The coordinate data of the waypoints that you can gather from Waypoint Manager using the decimal setting. You do not need to worry about altitude as it is assumed by contract configurator to be on the ground.   

`siteLAT = [-0.0492631496694876,-1.517718751,-6.520091272]`

`siteLON = [-74.614253751157,-71.906177285227,-144.0394052]`

`terminalLAT = [-0.0657987936980026,-1.523578027,-6.528841525]`

`terminalLON = [-74.6234648947342,-71.89942326,-144.0300105]`

### Continuing Flights
The last item you need to define are the continuing flight locations for multi site missions. In this setup the number in the list is the next airport to be flown to on the mission  

`siteMultiFlight = [0,2,1]`

For example: If you have a multi flight mission to the Island Airfield then the connecting flight will be to site 2 on the index. All the indexes begin and the number 0 and increment by 1 with each comma in the list. The continuing flight from the Island Airfield in this example would be the Desert Airfield. The first index of the multiflight list is always 0 as it is the KSC.

### Adding More Bases

To add more bases to the lists, just add a comma after the last value in the list and input the information. The bases do not need to be in any specific order. Text for the names must be enclosed in "Quotations". Each new base needs all 7 data elements configured. Once you have added a new base, the contracts will start to make use of it automatically.

If you are building new bases it is a good practice to place your waypoints and collect the 7 variables as you go.    
 




