Use nsfimport to import the original ripped NSF file:  
![image](https://user-images.githubusercontent.com/19954754/50178397-63aa3e80-02d2-11e9-9f41-6e725c92966c.png)  
![image](https://user-images.githubusercontent.com/19954754/50178433-7cb2ef80-02d2-11e9-9b45-1f61a15de35e.png)  

Select File..Import NSF  

When importing, note the Track number.  Many tracks exist but you can only import one at a time:
![image](https://user-images.githubusercontent.com/19954754/50178501-b84db980-02d2-11e9-9af5-7f56db9207f5.png)

Once imported, save it as a *.ftm format and reopen it in Famitracker.  


***

You will notice the first line has many of the instrument settings which will be carried throughout the song.
Note that it uses a simple instrument and handles all "instrument" effects using the effects channels.
This is not necessarily supported by NESmaker / GGsound /etc so we need to translate some of this to instruments.
Note NESmaker uses GGsound which has these limits:
http://www.gradualgames.com/p/sound-engine.html

![image](https://user-images.githubusercontent.com/19954754/50178612-05ca2680-02d3-11e9-88c2-a872dd76b1cf.png)

![image](https://user-images.githubusercontent.com/19954754/50178823-85f08c00-02d3-11e9-9dcc-abf4f121ad83.png)

The volume column is not supported so we need to translate this into note cuts (or stop sounds) and instruments.  
![image](https://user-images.githubusercontent.com/19954754/50178929-c3edb000-02d3-11e9-85bf-79a653093339.png)

V02 translates to Duty cycle.  Be sure to keep the Sequence # aligned with instrument # or it becomes an organizational nightmare to avoid inadvertently changing a sequence already used on another instrument.  
![image](https://user-images.githubusercontent.com/19954754/50178976-e54e9c00-02d3-11e9-9440-ee11974f8ee2.png)
![image](https://user-images.githubusercontent.com/19954754/50179069-20e96600-02d4-11e9-9ffc-bf9acbc70dd7.png)

Note cuts can be accomplished using the note cut or by creating a Stop Sound note.  Stop Sound seems to be more robust for NESMaker which uses GGSound
![image](https://user-images.githubusercontent.com/19954754/50179170-568e4f00-02d4-11e9-85df-f859e99d7f0e.png)  


![image](https://user-images.githubusercontent.com/19954754/50178777-6ce7db00-02d3-11e9-839e-5dfb4366b907.png)



