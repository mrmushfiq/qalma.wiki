The light radiation field coincidence test can be performed using QALMA following the simple procedure explained below. This section is divided into two separate sub-sections: Image Acquisition and Analysis. 

The light radiation field coincidence test can be performed using QALMA following the simple procedure explained below. This section is divided into two separate sub-sections: Image acquisition and Analysis. 

![](http://i63.tinypic.com/jgil5c.jpg)

Fig. 13: In-house built phantom for light radiation field coincidence test

### 6.1 Image acquisition

1.	The gantry, collimator and couch were set to 0 degree (IEC convention)
2.	The phantom (Fig 13) was built using a graph paper glued on the cork board, four board pins (BBs) at the corners of 10 x 10 cm square and a board pin at the center. The phantom was setup at 100 cm SSD on the table and aligned with the 10 x 10 light field set according to machine parameters. 
3.	The EPID is brought out so that the source to imager distance (SID) was 150 cm.
4.	Energy and the dose rate were selected.
5.	An image is acquired for 10 x 10 cm field size. 


### 6.2 Analysis 

QALMA light radiation field coincidence module can be accessed from the main window or simply by typing ‘ci’ in the command window. The coincidence can be checked using the following procedure:

![](http://i63.tinypic.com/esqpuq.jpg)

Fig 14: Light radiation field coincidence (automatic mode)

### 6.2.1 Automatic Mode:

1.	Load the image desired to be analyzed. To follow this example, the user can load the provided image ‘light_radiation.dcm’ from the ‘samples’ folder. The next step is to adjust the parameters. The default parameters are optimized for the sample image. Four small circles locate the position of the BBs. See Section 7 to make permanents change to the parameters.
2.	Check the number of BBs. If it’s not 4 then we need to adjust parameters.
3.	Object polarity is usually set to dark. For a different contrast where bright objects are to be detected, ‘bright’ can be checked.
4.	Radius should be selected as 1-3 if the procedure explained here is followed for image acquisition using the same phantom. If different BBs or setups are used the radius can be larger. 
5.	Contrasts: C (High) and C (Low) are adjusted to get a decent view of the BBs or until 4 BBs are detected. However, C (High) should always be larger than C (Low).
6.	Sensitivity and Threshold parameters are to be adjusted by ‘trial’ and ‘error’ until 4 BBs are detected.
7.	Filters can be adjusted if necessary 
8.	Click ‘Analyze’. A red and a green box appear for the inspection of the coincidence and Dice coefficient is shown at the top of the window. The closer the value is to 1, the better the coincidence is. 
9.	Analyze another image if necessary 
10.	Click ‘Reset’ to get the default parameters back.


### 6.2.2 Manual Mode:

Instead of the automatic mode, one can use the manual mode where the user can choose the BBs manually using the following procedure (Fig 15):

1.	Check the box ‘Activated’ to activate the manual mode
2.	Contrasts: C (High) and C (Low) can be used to get a decent view of the BBs
3.	Click ‘Analyze’
4.	A cursor will appear on the screen which is used to choose the four BBs one by one. Four blue cross marks are shown at chosen positions. The red and green boxes will appear to inspect the coincidence of the light and radiation fields. Dice Coefficient is shown at the top of the window.
5.	Click ‘Reset’ to get the default values for the parameters.

![](http://i67.tinypic.com/2niw8j5.jpg)

Fig 15: Light radiation field coincidence (manual mode)

