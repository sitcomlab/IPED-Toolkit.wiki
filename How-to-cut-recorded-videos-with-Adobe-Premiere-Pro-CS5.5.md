#### Table of Contents
1. [Preparation](#1-preparation)
2. [Start the application](#2-start-the-application)
3. [Windows in Adobe Premiere Pro CS5.5](#3-windows-in-adobe-premiere-pro-cs55)
4. [Sequence](#4-sequence)
5. [Import new videos](#5-import-new-videos)
6. [Synchronize and cut videos](#6-synchronize-and-cut-videos)
7. [Set positions](#7-set-positions)
8. [Improve overlapping borders with color-settings and brightness](#8-improve-overlapping-borders-with-color-settings-and-brightness)
9. [Export results](#9-export-results)
10. [HandBrake Converting](#10-handbrake-converting)

* * * 

## 1. Preparation

The computer, we use for cutting videos, is the iMac 27". First ask a lab-member for the password, then login with the user-account `sitcomlab`.<br/>
Before you start cutting and merging the videos, you should create 5 folders, e.g. on the desktop. Name them like:

```
- Project_yourName <!-- Mainfolder -->
------ SD CARD 1 (Left) <!-- Subfolder -->
------ SD CARD 2 (Center)
------ SC CARD 3 (Right)
------ results
```

Load the videos from the SD Cards into their corresponding folders. In the last folder `results` you will export your final results.

## 2. Start the application
* Now you can start **Adobe Premiere Pro CS5.5**. The screenshot shows you, where you can find it:

![Adobe_Premiere_Pro_S_1](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_1.png "Adobe Premiere Pro CS5.5")

* Create a new Project ...

![Adobe_Premiere_Pro_S_2](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_2.png "Adobe Premiere Pro CS5.5")

* ... and name it (e.g. `StreetName`) ...

![Adobe_Premiere_Pro_S_3](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_3.png "Adobe Premiere Pro CS5.5")

* ... then save it in your main-folder `Project_yourName`

![Adobe_Premiere_Pro_S_4](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_4.png "Adobe Premiere Pro CS5.5")

* The application will create a new project and ask you in a new window for requirements. Should the requirements not already set, please choose: **Eigene Vorgaben - IPED Videos**.<br/>
(If you can't see the requirements, you can find them in the GitHub-Repository in the folder `settings/Adobe Premiere Pro/iPED-Video.sqpreset`. Insert this file in the folder: `sitcomlab/Documents/Adobe/Premiere Pro/5.5/Settings/Eigene/iPED-Video.sqpreset` on the Mac. After that start the application again.

![Adobe_Premiere_Pro_S_5](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_5.png "Adobe Premiere Pro CS5.5")

* Please make sure that the settings are the same like in the following screenshots:

![Adobe_Premiere_Pro_S_6](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_6.png "Adobe Premiere Pro CS5.5")

![Adobe_Premiere_Pro_S_7](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_7.png "Adobe Premiere Pro CS5.5")

## 3. Windows in Adobe Premiere Pro CS5.5

* Please check before you continue, if you can see all windows/toolpanels of the application. Adobe Premiere Pro CS5.5 should look like the following screenshot:

![Adobe_Premiere_Pro_S_39](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_39.png "Adobe Premiere Pro CS5.5")

* If you can't see all windows/toolpanels, here is a list of the required elements. You can find them in the headerbar on the option `windows` (`fenster`). The list should contain the following selected windows:

Window | (Fenster)
------ | -------
Effects | (Effekte)
Effectsettings | (Effekteinstellungen)
Options | (Optionen)
Programmonitor or Programview -> *SequenceName* | Programmmonitor or Programmansicht -> *SequenzName*
Project | (Projekt)
Tools | (Werkzeuge)

* After that you can change their postions via **Drag & Drop** by using this button on the upper right corner of a window: ![Adobe_Premiere_Pro_S_13](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_13.png "Adobe Premiere Pro CS5.5")<br/>
Blue areas show you possibilites to fix the window.

## 4. Sequence
* If Adobe Premiere Pro shouldn't already created a new sequence for you, you can create one by yourself. Click `Datei -> Sequenz`. The sequence should be created with the corresponding requirements (see: **2. Start (Adobe Premiere Pro CS5.5)**).

![Adobe_Premiere_Pro_S_8](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_8.png "Adobe Premiere Pro CS5.5")

## 5. Import new videos
* Open the **Finder** on the Mac and navigate to your video-folders. Insert them via **Drag & Drop** to the upper left window **Projekt: <StreetName>** of Adobe Premiere Pro.
* Then you can easiely add them via **Drag & Drop** to the **sequence-window**:

![Adobe_Premiere_Pro_S_9](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_9.png "Adobe Premiere Pro CS5.5")

## 6. Synchronize and cut videos
* The next step is to synchronize the 3 videos. Expand the **audio-sequences** by clicking on the little triangles and press `CTRL & +` (`CTRL & -`) on your keyboard to zoom in (zoom out) the audiotracks. An alternative is to use the **toolbox** on the rigth upper corner. With the **hand** you can navigate through a video-/audio-sequence, with the **magnifying glass** you can zoom in and for selecting or moving a video-/audio-sequence choose the **cursor** on the top of the toolbar:<br/>
![Adobe_Premiere_Pro_S_12](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_12.png "Adobe Premiere Pro CS5.5")

* Now it is very easy to find your hand clapping-signals which you made when you recorded the videos: 

![Adobe_Premiere_Pro_S_30](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_30.png "Adobe Premiere Pro CS5.5")

* After that set the **red line** at the end of the latest hand clapping signal and move all other video-/audio-sequences so that they stand in one line (synchron):

![Adobe_Premiere_Pro_S_31](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_31.png "Adobe Premiere Pro CS5.5")

* Cut all videos until the red line, by using the little triangles on the video-sequences:

![Adobe_Premiere_Pro_S_32](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_32.png "Adobe Premiere Pro CS5.5")

![Adobe_Premiere_Pro_S_35](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_35.png "Adobe Premiere Pro CS5.5")

* Next **mark all videos-sequences**, by clicking and holding the `SHIFT`-key on your keyboard and move them back to the begin of the main-sequence:

![Adobe_Premiere_Pro_S_36](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_36.png "Adobe Premiere Pro CS5.5")

![Adobe_Premiere_Pro_S_37](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_37.png "Adobe Premiere Pro CS5.5")

* Because we have 3 audiotracks, don't forget to **deactivate the left and right audiotrack**, so that no audio problems occors in the final result because of audio overlapping:

![Adobe_Premiere_Pro_S_14](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_14.png "Adobe Premiere Pro CS5.5")

* After that, do the same cutting technique for the end of the video-sequences:

![Adobe_Premiere_Pro_S_38](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_38.png "Adobe Premiere Pro CS5.5")


## 7. Set positions
* Now it's time to place the videos to their right position via **Drag & Drop** in the **programview-window**
* You can easily move, rezise and rotate the videos by using on the white videoframe in the **programview-window**
* Try to optimize your overlapping borders with less distortions:

![Adobe_Premiere_Pro_S_10](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_10.png "Adobe Premiere Pro CS5.5")


## 8. Improve overlapping borders with color-settings and brightness
* If you're done with the previous step, it's time for fine tuning. In the under left window **Effects** expand the **Videoeffects -> Colorsettings** (Videoeffekte -> Farbkorrektur) and set **Brightness and contrast** (Helligkeit und Kontrast) and **color balance** (Farbbalance) via **Drag & Drop** to each video-sequence:

![Adobe_Premiere_Pro_S_15](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_15.png "Adobe Premiere Pro CS5.5")

* Then click on a video-sequence and correct for example the brigthness, so that the video-borders approximately disappear:

![Adobe_Premiere_Pro_S_16](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_16.png "Adobe Premiere Pro CS5.5")

* When you finished all steps, don't forget to save your project! You can use the shortcut `'CMD' + 's'` on your keyboard, if you want.

## 9. Export results

* Before you start the exportation, please make sure, that you saved your project! You can use the shortcut `'CMD' + 's'` on your keyboard, if you want.
* Next click on the sequence in the **project-window** to mark it.
* Then click on the headerbar `Datei -> Exportieren -> Medien`

![Adobe_Premiere_Pro_S_17](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_17.png "Adobe Premiere Pro CS5.5")

* Adobe Premiere Pro opens a new window.
* Because the browsers need different video-formats/video-codecs you have to export your result twice.
* First set the video-format to **Quicktime** and choose the requirement **IPED (MP4)** and check if all settings are the same like in the following screenshot:

![Adobe_Premiere_Pro_S_19](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_19.png "Adobe Premiere Pro CS5.5")

* Next, select/cut the video. Cut all black borders using the white rectangle. For a better view, e.g. to see the pixels/borders, you can zoom in/out over the middle dropdownmenue, which is located under the videoframe:

![Adobe_Premiere_Pro_S_24](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_24.png "Adobe Premiere Pro CS5.5")

* You don't need to select the video-size a second time (for the other video-format), so open a texteditor like **Textedit** on the Mac and note down the **Crop values**:

![Adobe_Premiere_Pro_S_20](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_20.png "Adobe Premiere Pro CS5.5")

![Adobe_Premiere_Pro_S_21](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_21.png "Adobe Premiere Pro CS5.5")

* After that click on **Warteschlange**.<br/> **Attention: Don't export it directly, because the application requires many resources to render the video and could delay, so that you will not be able to continue your work**:

![Adobe_Premiere_Pro_S_25](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_25.png "Adobe Premiere Pro CS5.5")

* Adobe Premiere Pro opens a new application called **Adobe Media Encoder CS5.5**, where you can set your **output-path** and an **output-name**:

![Adobe_Premiere_Pro_S_26](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_26.png "Adobe Premiere Pro CS5.5")

* Remember, don't start the export process before you haven't add the second videoformat to the queue. So go back to Adobe Premiere Pro and click on `Datei -> Export -> Medien` again.
* Choose **Theora** as video-format and as requirements **IPED (Theora)**.
* Then type in your noted crop values and add the export task to the queue:

![Adobe_Premiere_Pro_S_27](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_27.png "Adobe Premiere Pro CS5.5")

* Set an **output-path** and an **output-name** for this video:

![Adobe_Premiere_Pro_S_28](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_28.png "Adobe Premiere Pro CS5.5")

* And finally start the rendering process with the Playbutton (This may take a while... so enjoy a coffee or a nap ;) ):

![Adobe_Premiere_Pro_S_29](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_29.png "Adobe Premiere Pro CS5.5")

* After the rendering process, don't forget the last step!

## 10. HandBrake Converting
* Because of better Browser support, we need to convert the created `.mov`-files to `.mp4`-files.
* So open the application **HandBrake**:

![Adobe_Premiere_Pro_S_40](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_40.png "HandBrake")

* Click on **Source** and choose an exported `.mov`-file. Then click on **Browse...** and set the output-path and output-name:

![Adobe_Premiere_Pro_S_41](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_41.png "HandBrake")

* Next set the **Video-Codec** to `H.264 (x264)`,
* the **Framerate (FPS)** to `Same as source` with a `Variable Framerate`
* and the **H.264 Level** to `5.2`.
* After that open the **Picture Settings**

![Adobe_Premiere_Pro_S_42](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_42.png "HandBrake")

* In the popup set the **Anamorphic** option to `Custom` and make sure that the checkbox **Keep Aspec Ratio** is `checked`:

![Adobe_Premiere_Pro_S_44](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_44.png "HandBrake")

* Then change the **Display Width** to the width of the  source, e.g. `5760.00`:

![Adobe_Premiere_Pro_S_46](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_46.png "HandBrake")

* Then increase the **Width** to the width of the  source (or display width), e.g. `5760`. Not sure why, but you have to set this value manually by using the up-arrow:

![Adobe_Premiere_Pro_S_47](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_47.png "HandBrake")

* After that `uncheck` the checkbox **Keep Aspec Ratio**.
* Then increase the **Height** to the height of the  source, e.g. `1080`. Not sure why, but you have to set this value manually by using the up-arrow:

![Adobe_Premiere_Pro_S_48](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_48.png "HandBrake")

* Make sure that the **PAR Width** and **PAR Height** have the same values like the **Width**. If there is an other value, something was wrong. Then do the previous steps again:

![Adobe_Premiere_Pro_S_49](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_49.png "HandBrake")

* If everything was okay, continue with **Cropping**. Choose `Custom` and decrease all values to `0`. Not sure why, but you have to set this value manually by using the down-arrows:

![Adobe_Premiere_Pro_S_50](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_50.png "HandBrake")

* When you're done, you can close the window **Picture Settings**:

![Adobe_Premiere_Pro_S_51](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_51.png "HandBrake")

* Make sure that all settings are correct, see **Picture Settings** at the bottom of the window. There should be something like the following screenshot:

![Adobe_Premiere_Pro_S_52](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_52.png "HandBrake")

* Finally you have the possibility to **Add** this task **to Queue** and do it for an other video or **Start** the conversion directly:

![Adobe_Premiere_Pro_S_52](https://github.com/sitcomlab/IPED-Toolkit/raw/master/wiki/Adobe_Premiere_Pro_S_52.png "HandBrake")