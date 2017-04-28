Project: Console 14

Date: 24

Objective: Work on the Maze

Progress Today: The Maze is finally installed and Now I get to begin the process of incorporating it into the final UI for console 14. I ran into several BIG issues to start first of all when they were building the maze a feature was added to keep the homing screws in place but while installing the screw got moved to far away for the sensor to sense it. Because of this we now need to get underneath the console and move the crew closer the only issue is that it was designed not to be moved so It took us the rest of first period just to move the screws in. 

Challenges: The screws were not close enough to the homing sensors.

Moving forward: Next, we will finish the maze.

Department: Software / Programming

Project: Console 14

Date: 25 April 2017

Objective: Make the maze work

Progress Today: Today I discovered a huge flaw in the hardware design and then came up with a solution so we would not have to take the whole maze out and redesign it. The problem was one of the pistons was hitting the timing belt and cause everything to stop working so the solution I found was to reset the home of that direction on the maze and then in the software artificially restrict the motion of the maze so that it cannot hit the timing belt.   

Challenges: See above

Moving forward: Next, I will work finishing the UI


Department: Software / Programming

Project: Console 14

Date: 26 April 2017

Objective: Finish The maze

Progress Today: Today I basically finished the maze and the game aspect of it. I with all the issues solved I added the actual game part of the maze where you need to get the ball into a certain amount of holes. I did this by creating to ints a current score and a wins score and in loop it is constantly checking if the ball has been dropped into one of the holes and if it has it will add one to win score and check to see if win score is equal to cureent score if this the case all the ball drops will raise and the gate will drop allowing the user to move onto the rest of the arcade.
`  if(digitalRead(sensor1)==LOW)
  {  digitalWrite(piston1,HIGH);
delay(1000);
     currentScore = currentScore + 1;
   } 
   if(digitalRead(sensor2)==LOW)
  {  digitalWrite(piston2,HIGH);
delay(1000);
     currentScore = currentScore + 1;
  } 
   if(digitalRead(sensor3)==LOW)
  {  digitalWrite(piston3,HIGH); 
delay(1000);
     currentScore = currentScore + 1;
  }
  if(digitalRead(sensor4)==LOW)
  {  digitalWrite(piston4,HIGH); 
delay(1000);
     currentScore = currentScore + 1;
  }
   if(digitalRead(sensor5)==LOW)
  {  digitalWrite(piston5,HIGH); 
delay(1000);
     currentScore = currentScore + 1;
  }
   if(digitalRead(sensor6)==LOW)
  {  digitalWrite(piston6,HIGH);
delay(1000);
    currentScore = currentScore + 1;
  }
  if(currentScore == winCount)
     {
       digitalWrite(piston1,HIGH);
       digitalWrite(piston2,HIGH);
       digitalWrite(piston3,HIGH);
       digitalWrite(piston4,HIGH);
       digitalWrite(piston5,HIGH);
       digitalWrite(piston6,HIGH);
       digitalWrite(ballExit, HIGH);
     }
  } `

Challenges: none today.

Moving forward: Next, we will review what needs to be done

