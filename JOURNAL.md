Title: "Kepler's Keyboard"
Author: dc-prog-cmnd (me obv)
Description: A custom 75% keyboard with a rotary encoder
created_at: "2026-10-14"
---------
# October 14: Brainstorming the Design and getting the Matrix Down 
Spent a bit of time just browsing keyboards to see what I want to design and how I want the layout to be, and then created a matrix for the keys. 
<img width="1069" height="430" alt="image" src="https://github.com/user-attachments/assets/b074f14a-9f82-4a92-864a-9a5afab4112e" />
(Time Spent: 1 hour 15 minutes)

# October 15: Microcontroller Layout
I decided that I'd attempt to make a wireless keyboard. This came with a set of problems: the main one being about the battery. Also, because I have never designed a full sized keyboard I have never used a daughterboard. Overall, I'm pretty confused, but I mapped the matrix onto the microcontroller. (Oh yea I chose the nRF52840) 
<img width="1158" height="758" alt="image" src="https://github.com/user-attachments/assets/1feba451-d74b-4779-bb88-ee74e920fe59" />
(Time Spent: 2 hours 5 minutes)

# October 16: Switching EVERYTHING...
So... I might have messed up. Somehow I didn't notice how gargantuan the base nRF52840 is. So, I made the move of switching over to the nice!nano, which is a smaller dev board of the nRF52840. That came with its own set of problems but also solutions. The dev board handles a good amount of the struggles with Bluetooth and the battery that I would have had. However, it wasn't all sunshine and rainbows. I had to redo the matrix because of the lack of GPIO pins on the nice!nano. Honestly, the matrix I first made was terrible anyways, not to say the current one doesn't need improvement. Long story short, the schematic is finished. 
<img width="1031" height="739" alt="image" src="https://github.com/user-attachments/assets/b3d49120-aaa9-41db-a26d-4f00f69a9d63" />
(Time Spent: 1 hour 30 minutes)

# October 17: PCB Editing (sorta)
The keyboard plugin isn't working for some reason, and my keys are all misaligned on the PCB editor. Also, I didn't think about this earlier, but my matrix doesn't match my actual key layout, so I have to do everything weirdly on the PCB editor. I wasted an hour trying to figure that out. I also switched my keys to 45-degree symbols just cuz. That was the only real progress made today. I also downloaded a library for stabilizers.  This has been the longest I have spent on the project so far, and yet it is the least amount of work that has been accomplished. >:C
<img width="906" height="604" alt="image" src="https://github.com/user-attachments/assets/8e22d2e8-cd5b-4dd2-8730-bbd026c6e92b" />
     (Time Spent: 2 hours 15 minutes)
     
# October 18: The day of reckoning...
So I made negative progress today. Yes I went backwards. So I got to the PCB routing part, and I was doing pretty well. Actually, no I wasn't; it took me way too long to get the connections to work. And I finally had everything ready and almost complete. Until I realized I didn't have space for the connections to the GPIO pins. 
<img width="1277" height="532" alt="keyboardproto" src="https://github.com/user-attachments/assets/eeef0b47-72e2-4ef9-ad43-34bac2895696" />
So, instead of doing the normal thing, like switching to the back (which I forgot I could do) or just having the connections go outward more. I decided to redo my matrix. Honestly, I don't know why I chose a square matrix; I should have just matched the keyboard layout.  
<img width="1245" height="617" alt="newmatrix" src="https://github.com/user-attachments/assets/d5eb7708-0d62-4a5b-8830-ce670ff2b07b" />
So I did that, but  when I did it ended up not working when I tried to use the Keyboard Placer plugin. I then scoured the internet for a fix, to no luck. So, I decided to switch back to the square matrix. In total I have wasted countless hours of my time, and I just ended up farther back than when I started. 
(Time Spent: 4 hours 10 minutes) 

# October 19 - 23: Routing the PCB
I stuck with the square matrix. Routing was the worst thing I did. I started over like 2 times when I realized that I made mistakes with the patterns I wanted to do. I spent forever getting the wires to work, and near the end I thought I would have to start over because I forgot to finish one of the wire patterns from the earlier steps. Luckily, I managed to figure it out after a whole lot of trial and error. This was probably the most mind-numbing part of this whole project. It took me forever because of little mistakes I made from trying to rush it. The main  takeaway I learned is that you shouldn't use auto-route too often and should leave space properly; otherwise, you're cooked. 
<img width="1253" height="491" alt="image" src="https://github.com/user-attachments/assets/8887fbbc-2fb4-45c6-be16-dae556d508a3" />
(Time Spent: 5 hours 30 minutes)

# October 23 - 25 Actually Routing the PCB
So it turns out that I put the microcontroller in a spot that you couldn't connect the USB to it. You can see this in my previous image. I felt pretty stupid afterwards. I was really considering adding a daughterboard at this point, but I stuck it out. I redid the PCB, and I decided to do a time-lapse this time because I wanted to see how much I've improved. It felt nice seeing how much faster I've gotten, but I am still pretty slow. Also, I didn't finish the PCB in my time-lapse for 2 reasons: the first reason was that it was like almost 2 A.M. and the second reason was it was going to take away all the aura of the time-lapse. I knew that the last 10 traces were beyond cooked, and I wasn't going to be able to finish them in a reasonable time for the time-lapse. I didn't want to spend over 1/3 of the time-lapse on 10 traces. But it's still tuff. 
<img width="1203" height="570" alt="image" src="https://github.com/user-attachments/assets/3c38e871-49b9-4fa5-963b-6147f753754b" />
https://youtu.be/dmbHNU57efs  (Time-Lapse Video)
(Time Spent: 3 hours 20 minutes)

# November 5 - 23
I took a little bit of a break... But I came back stronger than ever. I finished the layout, then I realized that I needed a plate, and I was low-key lost on what I should make for my plate. I used a tutorial on how to make a plate that I was also using to help with my PCB design. And he was using the same material as a PCB, which I thought was a good idea, so I did that. Then, I had to start on the case. Honestly, it wasn't that bad except for the times it was. Though I eventually finished the case, I didn't know how to make Bour Holes (or however you spell them) and then I made one and then I realized that they were off center so I might have used the a.i. on Fusion to realign everything, so... that wasn't my best moment. Finally, I finished it. 
<img width="892" height="560" alt="image" src="https://github.com/user-attachments/assets/8ec4a32a-5066-40f4-909a-ebac5cd94561" />
cool right?!
<img width="1386" height="794" alt="image" src="https://github.com/user-attachments/assets/17baa8ea-b94e-4253-a7a2-a8c9c3ee2168" />
(Time Spent: 6 hours 30 minutes)

# December 27-31
I'm back... It got rejected. (Most because I'm an idiot) I forgot to add the keys and keycaps as well as finish the BOM. 
<img width="1036" height="632" alt="image" src="https://github.com/user-attachments/assets/05358f89-dda7-449f-bee0-afd603b80a36" />

Anyways I locked in and finished the assembly file. 

Also, I completely forgot that the plate was supposed to have a hole for the encoder and reset button so I fixed that as well.
(Time Spent: 2 hours)
