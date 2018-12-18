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
Update: I'm tempted to replace all the "--" Note cuts with Stop Sound notes as these seem to be more robust, especially with sound effects.  The problem is then when doing an instrument replacement, these notes get changed with it which is a problem with music tracks where its hard to filter the stop sound notes out from the regular notes without using "--".  
I would probably finalize a track (if i know i'm not going to change it anymore) with stop sound notes but too much work as long as still modifying the track.  
![image](https://user-images.githubusercontent.com/19954754/50179170-568e4f00-02d4-11e9-85df-f859e99d7f0e.png)  

I typically name my instruments after the effects envelopes I've applied  
![image](https://user-images.githubusercontent.com/19954754/50179332-c0a6f400-02d4-11e9-8058-784fb95da634.png)  

NESmaker supports import of files that are 256 rows x 3 Frames or lower.  Anything longer than that will get an error when importing to NESmaker.  I like to Export to a Temp Text file and import into NESmaker to make sure I didn't create an error so i still have the old text file to reimport if needed.  NESmaker is very finicky about the format (no hyphens in name, etc refer to tips & tricks section) so its good to import a draft file first to make sure it work.
![image](https://user-images.githubusercontent.com/19954754/50179399-efbd6580-02d4-11e9-9d82-bcbd5a150ef8.png)  

Original tracks are often much longer than allowed by NESmaker, so need to cut and paste and patch together the section you want most.  I often break it down into sub-songs.  
![image](https://user-images.githubusercontent.com/19954754/50179547-4c208500-02d5-11e9-82df-958403188172.png)  

Here is my transposed file with changes i made circled.  Notice I started my track from a copy/paste from the middle of the original track.  So i had to copy some of the effects settings down from the top of the other track which were inherited from the place I cut.  The V02 is probably not necessary/used in NESmaker but I added the Duty set to 2 to take care of that.  I've also found that where the P (Pitch) effect is used, the Duty set to 2 is also a good replacement.  Trying to use the actual Pitch effect in the instruments tab makes it sound very different.  
![image](https://user-images.githubusercontent.com/19954754/50179650-91dd4d80-02d5-11e9-8c11-a8008856221d.png)

The frames won't likely line up so that is the tricky part.  When starting a new frame, you may need to replay the notes at the top of the frame that are supposed to be carried through (A#4 on Pulse 2 is example here, other notes were stopped before this) or else you  will hear the note drop out in NESmaker when crossing frames (might be a ggsound thing).
![image](https://user-images.githubusercontent.com/19954754/50180140-d3222d00-02d6-11e9-84eb-37bf2b3a74b6.png)  

Here's an example from a different song which shows how i had to re-apply the note sounds to fix the note dropout when imported into NESmaker:
![image](https://user-images.githubusercontent.com/19954754/50180387-75daab80-02d7-11e9-9f30-23e7fdddc4ae.png)

Here's an example of transposing a Sound Effect.  I created an instrument which follows the Volume scaling shown in the sound effect.  I like to leave the effects channels in the transposed files not because they do anything (they don't seem to have an effect once put into NESmaker / ggsound) but so i can remember what the expected instrument is supposed to look like and where the effect sound cuts are supposed to happen. 

_**Update: Use the Stop Sound Note instead of the "--" to stop a sound effect or you will get strange cuts in your music when you play a sound, etc.  Probably a good tip in general only to use the Stop Sound since the "--" sound cuts seem to be buggy in NesMaker / ggsound.  But the drawback is when replacing instruments, the stop sound note will get replaced as well so for music its still easier to use the "--" note as it won't get hit by instrument replace.**_

From this transpose I can see the volume envelope I need and that I need a Duty 2 (V02) and a sound cut note.
I also like to double up the sound effects on both Pulse channels to give the stereo effect
![image](https://user-images.githubusercontent.com/19954754/50180522-d4078e80-02d7-11e9-89da-8c3fabcab261.png)  








