Winston-Lutz module can be opened from the QALMA main window or simply typing ‘wl’ in the command window in Matlab. One can perform the test using the following procedure below:

![](http://i68.tinypic.com/24euijs.png)

Fig. 9: QALMA Winston-Lutz module

1.	Click ‘Load Image’ and select ‘img_winston_lutz.dcm’ from ‘sample’ folder provided with the QALMA package
2.	Two binary images will appear on filter I and filter II with two white objects, one of which would be the ball and the other one would be the radiation field with the ball removed from the initial image. The user can use the slider or text box to change the filter parameters to find the appropriate of the objects using trial and error. The example here (fig. 9) shows a proper setting, which will vary for different images.
3.	Zooming parameter can be changed to achieve a clear view of the images. Zoomed in view will be shown with the increase of the parameter and vice versa. 
4.	The default value for the magnification factor is 1, which measures the distance between the centers of the radiation field and the metal ball at the isocenter. Change the magnification factor if the distance is desired to be measured at the EPID. 
5.	Type the resolution of the EPID which can found at vendor’s manual. Setting the value to 1 will measure the distance at the imager. If want project the distance at the isocenter then find the magnification factor = SID/SAD. Often SID = 150 and SAD = 100 which makes the magnification factor 1.50.
6.	Add comment if you have any. Comment section can be used to mention the angle and whether the image belongs to the test for Gantry, Collimator or Couch. 
7.	Click ‘Analyze’ to complete the analysis (fig. 10).
8.	Click ‘Add image’ to analyze another image.
9.	Generate Report
10.	Click ‘Home’ to go the QALMA main window

![](http://i68.tinypic.com/2rpw76r.png)

Fig. 10: Winston-Lutz test (Result)
