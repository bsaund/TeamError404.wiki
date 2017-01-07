
#Robot Point Strategy 

Autonomous:

* 30 points for each beacon, we should do it!

* If we get both beacons, we receive 60 points

* Park on center, involves knocking over yoga ball (points)

* Autonomous is important in this game


##Vocab

* PID: proportional integral derivative 

* Gyroscope: measure angular velocity 



##10/23/16

Today we decided how we wanted to get the beacon in tele-op
First, we walked the robot's path at a speed we thought the robot would go to see if it was possible for us to do two beacons or just one. We decided on just trying to get one beacon and parking in the center vortex. 
1.Turn right 90 degrees
2.Go forward until past line
3.Turn left 90 degrees
4.If you see white, turn right; else go forward
5.Use camera to see which side is right color
6.Line follow

Maybe turn up after seeing line then use camera to see which side
Steer toward color


##10/30/16 Emily's Entry

Today we found out that our D.C. Motor controller might have an issue that was caused my the manufacturer so we decided to write an email to modern robotics and to check the connectivity on the computer. Also, we decided that we either need to get a new cable to connect the core power module and phone or collars. One of our coaches has access to a 3D printer, so if we can find plans for the collars online he can print them for us.

##10/30/16 Lillian's Entry


Today we had an error that we have had often last year: cannot connect ALOO. It was working last week, and we have decided to solve this problem so we do not have to deal with it anytime in the future. We looked up the error, and we have found that this has been an issue for other teams as well. FIRST posted a report last year about this error, and it recommends that we send our part that connects to the phone to be replaced by Modern Robotics. We are also looking into printing a 3D collar for the robot.

For our outreach, we have decided to do a workshop at the Green lake library in either January or/and February. We have just contacted a staff member at Northeast Public Library. 

We are also working on aligning our accelerator and our ball shooter so they can work together. 


##10/30/16 Maddy's Entry

From the build team standpoint, we have straightened out the conveyer belt and we are currently figuring out a way to attach the accelerator. Ben doesn't think that we will be able to use the accelerator, but Jacob is figuring out a way to attach it to the conveyer belt. An issue that may not be that big, but a small thing that I have noticed, is that the conveyer belt is very wobbly and whenever you bump the robot. I don't know if that will effect the way it drives, but we may have to find a way to strengthen the way it is held up. Right now, it is only connected by one connector. This was a very messy entry hahaha sorry :) 

##11/6/16 Lillian's Entry

Today we tilted the ball shooter back so it was supported by the end of the robot instead of the more flimsy piece of metal that we had hooked on. This enabled us to put the accelerator on in it's place because it had the room it needed. The electrical team had some issues today, and we are still getting two errors. We are emailing Modern Robotics and other FIRST teams to find out what's wrong. It appears that the individual modules are working fine, and when we test them they come out as good. Hopefully we can figure these errors out before the first competition in a few weeks so we for sure have tele-op. We also need to start working out our autonomous. 

In terms of outreach, we set up a workshop at the Northeast Library Branch and a couple members talked to the director of the program at the library yesterday. We are going to set up a robot game and give kids a presentation on how robots work and hopefully get them interested in FTC or FLL. 

##11/20/16: All About our Outreach!
Today we had our outreach at the Northeast public library branch. It was very successful, and we had an awesome turnout of about 12 kids! We had them build lego robots which they later either programmed or controlled by bluetooth on a course. It was a blast, and we had a couple parents talking about starting their own FLL team! 

##12/1/16: Programming Team Entry
We started the autonomous program, it currently does nothing useful, it just repeatedly goes forward and backward. We also started setting up the gyro. also found out that the ghettobot's current Armour is dangerous. We ordered some geared motors (neverest 60 and neverest 3.7) to replace the current gear system.

Dear Build Team, tomorrow you need to:

1. You will need to find us a place on the robot where we can mount the gyroscope vertically, (the white side needs to be facing towards the sky in order for it to work). So, please find a stable place to this to live.
2. Lets make it so all four wheels can touch the ground so we can move!
3. Tomorrow, think about replacing the current shield with a wooden one (lets not use plexiglass, last year we had issues with it)
4. Lets remove the old shield, and make the bot safe, no sharp things. (Julian cut himself last night)

For Programming Team:

1. Use gyro to make precise turns

##12/4/16: Julian's Entry

Today we attempted to get the gyro working in our autonomous, failed. stay tuned for more

Build Team (Maddy)
Today the build team worked on the arm. We added foam to the arm and added another segments to the arm to get the arm to press the button exactly. We made the arm smaller so it wouldn't hit the wheel that's supposed to launch the ball. We also added cardboard around the wires to protect them, since last time we didn't pass hardware inspection because of that. Julian, one of our programmer cut his thumb on our plastic shield, so we switched to cardboard. We just need to make a door so we can access the on and off switch. oooooo, I just found out that the beacon button is 12.75 inches high, so that will mean that the arm will have to reach at that angle. Ben added the wheel to the gear system and so now the ball will go forward. We also added duck tape where the conveyer belt is to create a channel for the ball to go down the track more FLUIDLY. We added weights to the back of the robot for the drive wheel, so they have more traction. Jacob was not here today, but will hopefully come this week when the gear box gets here to replace our incredibly complex, but genius gear system that always slips while it runs and because of the movement of the robot. The build/drive team are going to come on Thursday and Friday and the programming team is coming on Wednesday, Thursday and Friday. Cool, alrighty then, I'm done.

For Next Meeting:
-work on auto test
-make sure fits 18 by 18
- reconfigure shield 
- cut plexiglass on phone
- rework gear system when gears arrive

##12/7/16 Emily's Entry

Today Julian and I met with Brad. On Skype, he went over our code for tele-op with me to make sure I understood. After that, we made a goal to get the robot to move 90 degrees using the gyro. Lillian and Brad had already gotten the gyro to register its facing, so all we had to do was create a while loop and paste some code in from our tele-op. Luckily, it worked on our first try and the robot turned 90 degrees to the right.

##12/8/16 Emily's Entry

Today everyone was here but Ben. First, the whole team talked to Brad and came up with a to do list. While Lillian, Julian, and I updated GitHub the build team talked to Brad about the new motors that came that were recommended to us by the Bearded Pineapples. After the build team went downstairs to work, Lillian, Julian, and I wrote code for making the robot turn n degrees in autonomous. After writing it, we found 3 problems. Here are our solutions to those:
* Problem: The robot would not turn left, only right. 
* Solution: add a new while loop (original said if current angle is less than desired angle, turn right) to say if current angle is more than desired angle, turn left.
* Problem: The robot would keep going forward and never stop.
* Solution: put a current angle check/update in the while loop.
* Problem: The function would only work once, because if you told it to move 45 degrees twice, it wouldn't turn the second time because it would already be at 45 degrees.
* Solution: we changed the variable angleZ (the facing of the robot) to current angle, so that you would write it as turn to 45 degrees then later turn to 90 degrees instead of turn 45 degrees then again turn 45 degrees.

##12/9/16 Emily and Julian's Entry

Today we finished the go forward function and added lots of comments in the code to make it clear to ourselves and Lillian. Also, during that time Brad was talking to the build team, so we just figured it out on our own! We also put together the program to make the robot go forward, turn right, and then go forward. Our goal is to make the robot push the ball off the center vortex and park there tomorrow during the autonomous period.

##12/28/16 <Insert Title Here> Julian

Are you actually reading this? please circle one: yes/no
Anyway today we took apart the shooter mechanism we had built. We began building a new design where the picking up wheel shoots the ball directly into the vertical launching wheels. The capture and holding of the ball will be facilitated by a servo moved turnstile mechanism.
if you choose to keep reading turn to next entry                                    if not close this engineering notebook

## 12/31/16 Jacob update
The shooter is attached and can consistently shoot where we want it. The Beacon pusher and the ball feeder inner are attached. The shooter is a lot better because someone attached a price of tube above the wheels