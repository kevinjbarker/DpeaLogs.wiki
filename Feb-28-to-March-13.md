Department: Software / Programming

Project: Console 06 / Infinity Mirror

Date: 28 February 2017

Objective: Check out the NeoPixel light strip we just ordered.

Progress Today: Today, Will, Liam and I attempted to use the NeoPixel light strip which we had just received. We are planning to use it in the Infinity Mirror, to be able to have a more interesting light display, which will complement the mirror itself. We downloaded some sample code online to test out the light strip, and we think it will improve the Mirror's demonstration a lot. Also, on Console 6, Will and I added a ziptie mechanism to slow down the ball before it reaches the sensor in Buoyancy, because before we've had a problem where the ball bounces back too far after hitting the piston before Ballchecking senses the ball, and therefore would think the ball isn't there. Now, we reduced the speed which reduces the bounceback.

Challenges: It took a little while to configure the NeoPixel code we found with our specific version that we have.

Moving forward: Next, we will install the light strip in the Infinity Mirror.



The first light sequence code we downloaded.

![](https://github.com/kevinjbarker/DpeaLogs/blob/master/IMG_20170228_115550.jpg)

The second light sequence code we downloaded, with a rainbow spectrum.

![](https://github.com/kevinjbarker/DpeaLogs/blob/master/IMG_20170228_120747.jpg)


The third light sequence code we downloaded and decided to use, which has a variety of different functions including RGB colors, rainbow, and fading.

![](https://github.com/kevinjbarker/DpeaLogs/blob/master/IMG_20170228_084423.jpg)

The ball moving down the track with the ziptie mechanism to slow it down.
Department: Software / Programming

Project: Infinity Mirror

Date: 1 March 2017

Objective: Install the NeoPixel light strip into the Infinity Mirror.

Progress Today: Today, Will, Liam and I worked with Andriana to install the light strip into the Infinity Mirror. First, we had to unplug everything from the Arduino, and put the Infinity Mirror on its side for easier access. Then, we removed the front disk and the glass disk, so we could access the mirror itself, and the ring in which the old LED strip was attached. Then, after removing the old LED strip and measuring/cutting the length of the new one, we used double sided tape to attach the NeoPixel light strip to the ring around the mirror part. Finally, before reassembling everything, we made sure to clean off the mirror as best as we could while we had the chance. Then, we set it up again and showed others.

Challenges: We weren't sure how to disassemble the Infinity Mirror at first, but Andriana (she designed it and built it) worked with us to take it apart safely.

Moving forward: Next, we will fix some UI issues with Console 10.


![](https://github.com/kevinjbarker/DpeaLogs/blob/master/IMG_20170301_113346.jpg)

The Infinity Mirror on its side with the outer ring removed, but with the glass pane still on.

![](https://github.com/kevinjbarker/DpeaLogs/blob/master/IMG_20170301_114213.jpg)

The new NeoPixel light strip was now on, and we cleaned the mirror before reassembling.

![](https://github.com/kevinjbarker/DpeaLogs/blob/master/IMG_20170301_121357.jpg)

The Infinity Mirror set up with the NeoPixel.

![](https://github.com/kevinjbarker/DpeaLogs/blob/master/IMG_20170301_122517.jpg)

Department: Software / Programming

Project: Console 10

Date: 2 March 2017

Objective: Work on the UI of Console 10.

Progress Today: Today, Will and I talked with Shaeer then did some work on Console 10. We added a new button to improve the flow and user experience of it. Also, Will and I noticed that there was existing code for a two player mode on Console 10, so we removed the side panels to access the cable to connect the slave tablet to the AMIBs. We tried it out, however, and noticed that we could get the two tablets to communicate, but not in the intended way. On the slave tablet, we opened up the Gyroscope scene while the master tablet was able to use the Pneumatic Arms game. When we tried to use the dial for the Gyroscope though, the plate did not spin, and the console lights started fading on and off erratically. We quickly turned off the console and disconnected it before anything strange and unforeseen could happen.

Challenges: We had never even known before that 2 player mode existed on Console 10, so it was interesting trying to figure out how it works.

Moving forward: Next, we will do some more work on the Infinity Mirror.

Department: Software / Programming

Project: Infinity Mirror

Date: 3 March 2017

Objective: Make a second type of demo for the Infinity Mirror.

Progress Today: Today, Liam and I talked to Mr. Tran and decided to make a new type of demo for the Infinity Mirror so we could have more than one. What we decided to use and create was a randomization demo. What it does is it cycles through 15 random positions using randomly created values for both Phi and Theta. We set it up so the demo can work alongside the light show in the NeoPixel for a very encapsulating display, which we showed to other students in mechatronics.

Challenges: None today.

Moving forward: Next, we will do some more work on the Infinity Mirror.

Department: Software / Programming

Project: Console 10

Date: 6 March 2017

Objective: Make some UI changes to Console 10.

Progress Today: Today, Will and I talked with Mr. Shaeer about the UI in Console 10, and how it needs some changes to the user experience to make it more accessible to users. For example, we've started to get rid of the ambiguous 'Next button' (the yellow arrow) and replacing it with regular buttons with text, because during various presentations we all noticed that the arrow was unintuitive and too subtle, and almost nobody knew what it meant (usually to just transition to a new scene).

Challenges: None today.

Moving forward: Next, we will do some more work on Console 10's UI.

Department: Software / Programming

Project: Console 10

Date: 7 March 2017

Objective: Make more UI changes to Console 10.

Progress Today: Today, Will and I talked with Mr. Shaeer more about Console 10's UI. He created a flowchart to show us a new type of scene he wanted us to create, which involved timeouts to check if the original user is still at the console. What we decided on and what I implemented is that the machine waits a minute, and if there is no activity then a scene pops up asking if the user would like to continue where the game left off or restart from the beginning.

Challenges: None today.

Moving forward: Next, we will do more work on Console 10's UI.



The complex flowchart.
Department: Software / Programming

Project: Console 10

Date: 8 March 2017

Objective: Make more UI changes to Console 10.

Progress Today: Today, when we arrived to P1 we noticed that the giant tank of water we have for Buoyancy on Console 6 broke! We're not exactly sure how it happened, but sometime while we were gone the tank must have split open at one of the corners, spilling water everywhere. Thankfully none of the electronics were affected (as far as we know) but we had to clean off blue stains from much of the console and the floor. Also, I did more development on Console 10, and I redesigned the Gyroscope scene's UI to remove the next button arrow and replace it with a more descriptive button of text.

Challenges: None today.

Moving forward: Next, we will do more work on Console 10's UI.


![](https://github.com/kevinjbarker/DpeaLogs/blob/master/IMG_20170308_090125.jpg)

The split tank.


The new Gyroscope scene.
Department: Software / Programming

Project: Console 10

Date: 9 March 2017

Objective: Make more UI changes to Console 10.

Progress Today: Today, I also started making some changes to the whole structure of the way the UI works on the consoles as per Shaeer's request. What we're going to try on Console 10 is make the experience more structured and more like a whole game instead of just separate mechanisms. What I've started doing is making it so the whole game will always start at one spot, and a player must progress through the entire Console instead of breaking the experience and picking any random game. Also, in the future we will start to do more work on Console 1, and I started by reorganizing the existing file structure on those tablets to make sense, and also actually updating the Github repository.

Challenges: I've also started to make more specific UI changes on certain scenes, and because I didn't write any of the previous UI code, some of it is hard to analyze and change.

Moving forward: Next, we will do more work on Console 10's UI.

Date: 10 March 2017

Objective: Work on Liams Maze.

Progress Today: Today I started work on a standalone project for Shaer. It is a variation on the maze we worked on earlier in the year. The Idea of this game is instead of guiding a ball through a maze to get a ball into holes in a certain order. Right now only one hole is functioning so my task is to get the maze code running with some modifications for the new dimensions of this maze. 

Challenges: This maze is not an exact copy of the other and has some annoying differences like where the homing sensors are placed

Moving forward: Continue development of the maze

Project: Console 06 / Maze

Date: 13 February 2017

Objective: Check out the NeoPixel light strip we just ordered.

Progress Today: Today, Will, Liam and I attempted to use the NeoPixel light strip which we had just received. We are planning to use it in the Infinity Mirror, to be able to have a more interesting light display, which will complement the mirror itself. We downloaded some sample code online to test out the light strip, and we think it will improve the Mirror's demonstration a lot. Also, on Console 6, Will and I added a ziptie mechanism to slow down the ball before it reaches the sensor in Buoyancy, because before we've had a problem where the ball bounces back too far after hitting the piston before Ballchecking senses the ball, and therefore would think the ball isn't there. Now, we reduced the speed which reduces the bounceback.

Challenges: It took a little while to configure the NeoPixel code we found with our specific version that we have.

Moving forward: Next, we will install the