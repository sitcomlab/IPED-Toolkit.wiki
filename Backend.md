1. [Create a Location](#1-create-a-location)  
2. [Create a Relationship between 2 Locations](#2-Create-a-Relationship-between-2-Locations)    
3. [Create a Video](#3-Create-a-Video)  
4. [Create an Overlay](#4-create-an-overlay)    

# 1. Create a Location

Locations are used to relate the IPED data to a fixed spatial reference point. Every data entered into the system will be related to a spatial location on the map. This is needed to create relationships among the data.  

You can add a new location by right-clicking onto the map and afterwards selecting the context menu entry "Add new location". A popup window will appear in which you can enter your data as needed.   

![Add location window](https://github.com/sitcomlab/IPED-Toolkit/blob/MIA/wiki/user-manual/window_create_location.PNG)

Beside adding the locations name, description and tags you can select an already existing video footage for the location from a dropdown menu. However, you can create a new video footage using the button "Add new video footage" (an introduction on how to create a new video will is given in section 1.3).  
You are also able to add overlays to the location, which will then be visualized on top of the footage in the frontend. It is possible to add more than one overlay. As with the video footages you can add new ones or make use of previously created ones.
Use the button "Save" at the bottom of the window to save your changes to the systems underlying database.

# 1.2 Create a Relationship between 2 Locations

Relationships are used to allow navigating between the different locations. When using the remote for navigating from one location to another, only locations which are referenced by the current lcoation can be selected.

![Adding a new relationship](https://github.com/sitcomlab/IPED-Toolkit/blob/MIA/wiki/user-manual/context_menue_new_relationship.PNG)

To add a new relationship, right-click on one of the two markers corresponding to the locations you want to interrelate to open the context menu. As shown in the graphic above you can add relations in both directions, either starting or ending at the location selected.  
Hence to create a bidirectional relationship between two locations you have to add both a relationship pointing from location A to B and a relationship pointing from B to A.



