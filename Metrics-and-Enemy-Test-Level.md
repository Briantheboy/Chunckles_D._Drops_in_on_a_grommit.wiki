# Metrics

Here are the player metrics for my level.

**How many Quake units for your narrowest path you want to use?**

128

**How wide is the standard path?**

256

**How wide are standard doorways?**

96

**What is the height and width of a standard cover?**

H: 48 ( can’t jump over) & W: 64

**How tall is a standard jump up?**

32

**How far is a standard jump forward (should feel natural and easy)**

160

**How far is a difficult jump forward (used sparingly or never)**

192

**How tall is your stair step height? The player should be able to run up it and it should look correct.**

8

**How steep of a walkable ramp do you want to use?**

144
 
**How tall are ceilings in a basic hallway / room?**

128

**How tall are ceilings in a confined hallway / small room?**

80

**How long is a short hallway / small room?**

400

**How long is a long hallway / big room?**

800



# Enemy Test Level
 
To test the enemy behaviors in Quake, I decided to make a test level where I studied how my stage’s enemies reacted in different scenarios and circumstances. Here are some of the most notable takeaways I had from my tests. Keep in mind, this isn’t everything I learned during testing. These are only some of the most fascinating things I discovered.


**Dog:**
Since I picked the dogs to be the swarmers of my map due to their high versatility on land, I was curious to see how they behaved when maneuvering around environmental objects. For this reason, I created a room full of pillars and spawned dogs in seemingly random locations. I quickly learned that the dog enemy’s collision box is fairly large, and quickly becomes stuck on nearby terrain. I can’t expect them to maneuver around close quarters mazes like in this image. 
![](https://github.com/Briantheboy/Chunckles_D._Drops_in_on_a_grommit/blob/main/Image/Screenshot%20(184).png)

**Fish:**
Despite fish enemies holding a very nuanced presence in my map, I was still incredibly excited to test out their behaviors. The behavior I wanted to spend the most time studying was their attack trigger behavior. Through a team effort with one of my best comrades, we were able to figure out that the rotfish do not attack the player unless their field of view is submerged completely in water. The fish will ignore the player, even if their legs are in the water. The player must have their entire screen submerged for the fish to pay them any mind.

**Knight:**
To put it simply, I learned that the knight enemies were fairly stupid. Prior to performing tests, I was already fully aware of how the knights were unable to jump, so I knew having any upper platform in an encounter with the knights would be tricky to implement correctly. For this reason, I attempted to have a higher platform that has a ramp leading up to it. I figured that this would allow the knight to go up and down the ramp to get to wherever the player is. I was wrong; once the knight spots the player, they will run towards them, WITHOUT FAIL. In that, they will flat out ignore the ramp behind them if they need to use it to reach the player. That is, unless the player is standing near the ramp. In the example I show in my screenshot, the knight is unable to reach the player. I will have to be crafty when implementing these enemies into my map.
![](https://github.com/Briantheboy/Chunckles_D._Drops_in_on_a_grommit/blob/main/Image/Screenshot%20(185).png)



