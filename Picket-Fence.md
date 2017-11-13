QALMA Picket Fence window can be opened by clicking the ‘Picket Fence’ button from the main window or simply type ‘picket_panda’ in command window.

![](http://i65.tinypic.com/eurhc5.png)

Fig. 5: QALMA Picket Fence window

### 3.1 Analysis:

 Picket fence analysis can be performed simply by following the procedure below:

1.	Click the “Browse DICOM” and load the image ‘img_picket_fence.dcm’ which can be found in the ‘samples’ folder provided with the QALMA package.
2.	QALMA expects the pickets to be vertical. If the image has horizontal pickets, it must be rotated. The image provided with the package has horizontal pickets. So, check the box and select 90 Degree. 
3.	Select the number of pickets you want to analyze. 
4.	Check the Magnification factor and the resolution of the imager. 
5.	Click ‘Go Fancing’. A cursor will appear. Choose the pickets one by one from left to right. The user must click the horizontal centers of the pickets as shown in the figure 6. The yellow markers show the chosen centers of the pickets. QALMA will finish the analysis by detecting the leaf position and edges. The gaps are located using the green lines and the position of the leaves are shown using red ‘*’. Couple of figures will be opened. Unless Profile (H) and Profile (v) is checked, please wait till the figures close by themselves.
6.	If you want to adjust the positions of the leaves, at first choose the column (bank position) and line number. Then click ‘+’ or ‘-‘ to move a line up or down. 
7.	Finally, ‘click recalculate. 
8.	If you want to restart the process with the same image click ‘Clear’.
9.	Generate a pdf report at the current working directory by clicking ‘Report’. To save file in another directory or in a different format, please select ‘File’ from menu and click ‘save as’.
10.	Go back to QALMA main window by clicking ‘Home’.

![](http://i68.tinypic.com/2v3o60y.png) 

Fig. 6: Picket fence analysis.

### 3.2 Adjusting Profile window (width) and level (center):

If you are using QALMA for the first time for your system, you might need to adjust the parameters, in case the default parameters could not generate expected result (fig. 6). 

![](http://i65.tinypic.com/208hdhg.jpg)

Fig. 7: Adjusting the profile width

A.1: If the position of the center ‘*’ is not located at the at the center (horizontally) of the leaves, then profile level is needed to be changed. Please increase or decrease the default number to shift the ‘*’ to the right or left. Even if the asterisk seems to be at the center, changing the level two or three pixels can drastically improve the result. 

A.2: The next step is to adjust the profile window (width). After following the steps 1-5 in section 2.1 check the box ‘Profile (H)’. Then an additional window will pop up with a horizontal profile. You can also keep it checked initially which will result in same outcome. As shown in the fig. 7, the two vertical red lines should enclose only one minima. Please, increase or decrease the values at the “Left” or “Right” text boxes on in window to move the change the position of the left and right window. To make these parameter changes permanent please see section 7.


### 3.3 Adjusting the filters:

Expected results might not be achieved due to the existing noise on the image depending on the quality of the imaging system. The user is expected to try different values of Weiner2 and moving average filters until desired result is achieved (fig. 6).

### 3.4 Magnify:

A magnification glass will appear once the ‘Magnification’ button is clicked (fig. 8). It can be turned off by clicking the same button again and pressing ‘Esc’ on the keyboard. 

![](http://i67.tinypic.com/2njzdyg.png)

Fig. 8: Magnification glass 
