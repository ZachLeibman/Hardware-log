# Xbox 360 hardware Repairs


### background:
Last summer I was at a yard sale and I found this old xbox 360 original being sold for dirt cheap. I paid 20 bucks for the system, two good controllers, two more controllers that have the thumb sticks basically chewed off, the connectors, some adapters, and a stack of games.

It has been sitting in my closet for a few months and I was originally gonna install an RGH hardware mod where I ran into one small roadblock: I CAN'T SOLDER. (yet) 

As I was considering sending it to someone who could mod it for me, I discovered a new exploit called Peer Pressure that was making it rounds in the console modding community. It's a softmod that uses a demo of Rock Band Blitz to install homebrew features such as the Aurora Dashboard and launching Xbox 360 game files off of a hard drive. 

I decided that I was gonna take that old xbox and use the peer pressure exploit on it.

---

## Process breakdown

### Part 1: Softmodding the console and the problem:

After following the setup instructions on the Peer Pressure's [Github Page](https://github.com/grimdoomer/Xbox360PeerPressure/wiki/Installation) and verifying that my console model is supported (it's a falcon), I ran the exploit  and found that during the process there was a big problem. 

I was faced with the infamous Red Ring of Death. (dun dun duuun.) 

After completing the exploit and verifying that the console boots the Aurora Dashboard, I realized that couldn't play anything on it due to the overheating. I couldn't even get through the character creator on Fallout: New Vegas :(

I decided that after checking the Aurora menu and seeing the CPU, Memory, and GPU temperature climbing:

<img src=https://github.com/ZachLeibman/Hardware-log/blob/cff1599ff7ec621d907a25e26c8f74a119aeb4e4/Xbox-360/Photos/2_climbing_temps.jpeg alt="photo1" width="300" height="400">
*Aurora displaying the console's rising CPU, GPU, and memory temperatures. <br>
<br>

I concluded that this system was overheating so I decided to open the system up and see if I can pinpoint the cause of its overheating. 

How hard could it be?

### Part 2: Finding the underlying hardware problem:

The first step to saving this xbox was to get the system open and see the inside. I started by removing the hard drive, the front cover, and the bottom grill piece. So far so good.

However, when I tried to to remove the clips that hold the housing in place. I found out that there was this one clip that was completely broken.

<img src=https://github.com/ZachLeibman/Hardware-log/blob/cff1599ff7ec621d907a25e26c8f74a119aeb4e4/Xbox-360/Photos/3_clip_gone.jpeg alt="photo2" width="300" height="400">
*Screwdriver goes straight through slot where release clip is supposed to be <br>
<br>
So after getting the rest of the clips released I was able to get all of them except for one.

<img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/5_oops_dropped_2.jpeg alt="photo3" width="300" height="400"> <img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/4_oops_dropped.jpeg alt="photo4" width="300" height="400"> <br>
Aaaand ... I dropped the console. Thankfully I was able to get the eject button assembly back on lol.

After that sheer heart attack I had the console eventually sat like this and I decided to say "f**k it" and pull the entire internals out the console without releasing that latch


<img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/10_IMG_1082.jpeg alt="photo3" width="300" height="400"> <img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/7_Finally_got_it_off.jpeg alt="photo4" width="300" height="400"><br>

Once I got the internals out I open it up to see it looked like King Tut's Tomb: <br>

<img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/8_king_tuts_tomb.jpeg alt="photo4" width="300" height="400"> <br>

...yeah so I took a can of compressed air and went ham on those parts. After plugging it back in and doing a power cycle I concluded it must have to do with the ancient thermal paste and fans being caked in dust. 

So after removing the disk drive and fan cover what I saw was shocking.

### Part 2.5: Disc drive side quest:

### Part 3: Fix attempt and making a decision:

---

## What I learned
