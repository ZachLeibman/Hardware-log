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

Time for a bit of a sidebar. Another issue with the console is the disk drive did not eject full stop. So before attempting to fix the fans I decided to take a crack at this:

<img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/11_drive_out.jpeg alt="photo4" width="300" height="400"> <br>

After another good dusting, I decided to try a manual disk eject. Found the gear tried to turn it and it wouldn't budge. after pulling out more dirt stuck under the drive I tried to turn it again and still nothing.

<img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/12_where_dust.jpeg alt="photo4" width="300" height="400"> <br>
*picture of the problem area <br>

I spent like 20 minutes trying to get this disk drive tray to extend and its not happening. I could have probably forced the tray and the chassis apart more in order too get access to the gear assembly and find out what was blocking it. However, I decided against it as I did not wanna damage the drive and the drive is probably dead considering this.

ok side quest over!

### Part 3: Fix attempt and making a decision:

After removing the cover and the disk drive I was met with this

<img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/9_disk_drive_gone.jpeg alt="photo4" width="300" height="400"> <br>

I decided to plug it in, turn it on and the fans didn't even more. This pointed to two hypotheses; one the fans are so coated in dust that they don't spin, two the motors in the fans could be dead.

The next course of action I decided was getting the fan assembly out of there.

<img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/10_fuck_ass_plug.jpeg alt="photo4" width="300" height="400"> <br>
*this plug was a real pain in the ass <br>

Eventually I got it out and cleaned the connectors with isopropyl alcohol just to be sure it wasn't a connection issue. The fans also were caked in dust so I did deep clean with isopropyl alcohol along with a lot of areas of the motherboard caked in dust.

After a cleaning I plugged the fan assembly back in and turned it on only to be met with the fans still not spinning. :(

This leads me to believe that the motors in the fans are fried so I decided that the only viable solution is to buy a whole new fan assembly.

Lastly was the thermal paste. I ended uo fliping the console over and removing the x clamps as seen here:

<img src=https://github.com/ZachLeibman/Hardware-log/blob/main/Xbox-360/Photos/14_x_clamp_removal.jpeg alt="photo4" width="300" height="400"> <br>

Finally I attempted to remove the motherboard from the metal housing when I took a step back from this project and thought about what would need to be done. I would have to remove the x clamps, remove the heat sinks, apply thermal paste, and put everything back together and test it and see if that did anything. While I could have went this route I felt this console has more underlying issues I was not even aware of. I declared this console as beyond saving. 

Time to take it out back.

---

## What I learned

So I didn't ending up getting the Xbox back to full working order. However, I did learn a lot from this fun project.

The first being I got to understand how game consoles, specifically the Xbox 360, is assembled. It showed me how from a hardware perspective each component feeds into the next. I also learned how to narrow down a hardware issue to it's problematic area rather than saying "yep this console is dead"

One of my biggest takeaways is how proper ventilation and cooling is crucial for a machine and that's mainly why the Xbox 360 S came out to address this issues. Growing up with the later models, I never fully understood them until after trying to fix it myself.

When all was said and done, I realized the time, money, and effort to restore this console was not worth it in the end. While I don't have a working 360 currently, for 20 bucks, I got two controllers, a stack of games, and a working peer pressure exploit drive. I hope to take what I learned and buy a trinity model of the Xbox 360 S and have a working system at some point maybe even utalizing a SATA HDD with a chassis.

That's the end of this project. Thank you so much for reading. If you liked reading it, reach out if you wanna talk about it more. My name is Zach and see ya!

### Extra Resources I Used

Softmodding
- [Peer Pressure — GitHub Repository](https://github.com/grimdoomer/Xbox360PeerPressure)
- [Peer Pressure — Installation Guide](https://github.com/grimdoomer/Xbox360PeerPressure/wiki/Installation)

Hardware Repair and Disassembly
- [iFixit — Xbox 360 Repair Hub](https://www.ifixit.com/Device/Xbox_360)
- [iFixit — Xbox 360 Teardown](https://www.ifixit.com/Teardown/Xbox+360+Teardown/1203)
- [iFixit — Xbox 360 Dual Fans Replacement](https://www.ifixit.com/Guide/Xbox+360+Dual+Fans+Replacement/3337)
- [iFixit — Xbox 360 Lower Case Replacement](https://www.ifixit.com/Guide/Xbox+360+Lower+Case+Replacement/3330)
- [Xbox 360 Complete Tear Down, Fix and repair video. To the point by JerryRigEverything](https://www.youtube.com/watch?v=5XCT1SqFlFg)

Additional Technical References
- [ConsoleMods Wiki — Xbox 360 Peer Pressure](https://consolemods.org/wiki/Xbox_360:Peer_Pressure)
- [ConsoleMods Wiki — Aurora](https://consolemods.org/wiki/Xbox_360:Aurora)

