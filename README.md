# Kepler's keyboard: A custom 75% Keyboard.
I started this a while ago, and I learned a lot of new things about electronics and design as a result. I started because I had a friend whose keyboard broke, and they usually buy really cheap membrane keyboards because mechanical ones are more expensive. So, I thought it couldn't be that hard to make one from scratch. (It was) So I'm planning to give it to them once I have it fully built. It was one of the most frustrating things I have ever done, but I think that the final product will turn out well (fingers crossed)
<img width="1036" height="632" alt="keyboardpic" src="https://github.com/user-attachments/assets/adcc92fe-b48a-4f0b-b2c8-c549f937cfaa" />
I finished the case, and I think that I'll make it out of wood. My school has got some saws for me to work with, and I think it'll be a fun challenge. I chose a sandwich mount because this is my first keyboard I designed, and it wasn't as difficult to design as the others. 

# Schematic
<img width="1353" height="625" alt="image" src="https://github.com/user-attachments/assets/2d47f7bc-8c8c-4310-9876-a51c0b4f5ff3" />
The build uses a nice!nano, similar to many other custom builds. I went with an encoder to make a little bit more unique. 

I tried going with a squarish matrix so the routing step was a little harder than it needed to be (more information about the process in my journal), but I eventually got it done. 

# PCB
<img width="645" height="317" alt="image" src="https://github.com/user-attachments/assets/0e687d55-ab08-40c4-b4d4-b36a6be91e0a" />

This is the 4th or 5th iteration of the PCB because of problems I encountered with wiring the keys. I based the design on the Keycool 84. 

# Plate
<img width="718" height="380" alt="image" src="https://github.com/user-attachments/assets/6248038d-2310-4dc4-84be-d1a120d0b26a" />

I'm using a sandwich mount for the keyboard, so this PCB will be my plate. (I almost forgot to add the holes for the encoder and the reset button.)

# Firmware 
A.I. and the ZMK guide helped me here because ZMK was troubling to figure out, but I eventually got it.
I made a separate repository for the ZMK setup and ended up just transferring the files over to the firmware folder of this repo. 
The ZMK Firmware docs explain how to flash the uf2 files (https://v0-3-branch.zmk.dev/docs/user-setup)

# Case/Assembly
I am going to make the case out of leftover wood that my school isn't going to use. I will likely get help from our ELAB teacher to operate the machinery. So, I will update with more complete steps on how to make the wooden case when the case is nearing completion. Other than that, you just have to mainly solder the diodes and key switches on for the PCB. I will likely upload a timelapse of the assembly process once everything arrives.

(all steps in designing are in the journal in my repo)







# Bill of Materials (BOM) 
(50) 25 mm M2 screws: $2.53 https://tinyurl.com/5n98z2yz

(1) Nice!nano Microcontroller: $25.00 https://tinyurl.com/3tfursab

(88) 1N4148W switching diodes: $1.48 https://tinyurl.com/yuc56zxs

(84) PCB mount Gateron switches: $14.40 https://tinyurl.com/54yru97z

(84) KeyCaps: $15.00 https://tinyurl.com/deyvam3y

(1) Push-button THT Switch: $2.85 https://tinyurl.com/bdfx883y

(1) Alps EC11E Rotary Encoder: $3.09 https://tinyurl.com/cxuhwpzk

(1) Lithium Battery 110mAh: $3.00 https://tinyurl.com/4nub9pdh

(1) Plate: $30.00 (JLCPCB)

(1) PCB: $27.80 (JLCPCB)

Wood for making the case out of: I already own

Total: $132.15

Total Estimate with Tax and Shipping: $199.65
