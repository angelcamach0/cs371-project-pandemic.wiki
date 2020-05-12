# Test Report

## The testing objectives - an overall testing strategy.

Testing our program involved testing whether the product we were developing behaved as intended or expected. There are no exact or completely objective and correct outputs or behaviors for our program so what was considered acceptable and what passed a test was often subjective in nature. 

We utilized an iterative development process so before each feature or implementation was integrated into our program, it needed to be tested as an individual component. Our strongest tool in testing our program is our GUI, as afterall, the GUI is meant to be a meaningful, and effective way to determine how the simulation is behaving. We were able to test the program with our GUI by running a simulation where land borders are Earth-Like, and also tested using runs where the simulation was confined to a small square made up of purely land in order to cut out factors which might complicate the testing. Also, we made use of print statements to see the inner execution order of the program, which will tell us if a new feature accidentally affected the execution order.

Testing our program involved four facets of testing, which will be discussed below:
+ Component Testing: where we test each component (classes) as an individual.
+ System Testing: testing the system as a whole.
+ Regression Testing: where we test that a new feature doesn’t break old features. 
+ Acceptance Testing: testing how well our program is satisfying user stories. 
---
## Component Testing 
### Board:
When it comes to our Board class and simulation itself, there are two main things to test: 
+ Whether the Board is set up properly. 
+ Whether the mechanic of disease spread simulation is working as expected. 

#### Board setup: 
First of all, we tested if a Board object would be set up correctly. For the simulation to work properly, every piece of the Board must be initialized as intended. Mostly, the Board should have the correct land borders, correct starting populations (like number infected 0, number healthy=starting population, etc), and airports correctly initialized. These features were tested using a combination of print statements and the GUI. Our land borders are set up based on a local image, so we were able to test whether land borders were initialized correctly by looking at the GUI and seeing that the shape of our world matches the image, and test whether the Board itself had correct land/water borders by printing whether a known location had the expected land/water value. We also tested the other Board initialization features in the same way, by looking at the GUI, by using print statements to ensure the Board values were initialized as expected (like printing out all of the initial populations and seeing they were the same, printing out the number of infected at each location and seeing they were all 0).

#### Board disease mechanics: 
In addition to the set up of a Board object, we also tested whether the simulation behaves as expected. Each mechanic of the disease spread is performed in one function or group of functions, allowing us to test both at the level of the entire disease behavior and on the level of individual simulation mechanics. For example, the number of infected in an individual block increases as part of one function, the short range travel from location to location is done in one function, the long range travel is done in several functions working together. 

To test each component we modified just one piece of one function, and examined whether it behaved as expected. What is “expected” or “acceptable” for our program is fairly subjective, as what is considered the correct output is deemed by us, there isn’t always an exact objective result which is acceptable. Thus, to test each component in Board, we used print statements to ensure that at the base level the component was behaving as expected, and the GUI to test whether the features behaved as expected on a larger scale. For example, to test long range traffic we had an idea of how many flights we want the simulation to implement, and where flights should happen, so testing involved printing how many flights happened, and between which locations, among other things, to ensure that our flight system was behaving as expected. We could confirm that our flight system was working as intended using the GUI as well, by running a simulation and examining long-range travel occuring, and whether it behaved as expected. This sort of testing was done for all of our Board/Simulation features, using print statements and examining the GUI in tandem to test each component individually.  

---
### Main: ###


This is where our program starts including our GUI and core program. There are three main windows in our program.
We tested if the GUI components in each scene are displayed as expected and if the interactable GUI components of each scene work properly as expected by running the program and interacting with the GUI ourselves. For example, in the scene of staring, deleting, or creating a scenario we tested if clicking on a scenario will initialize a Board with the information stored or clicking on the initialization button will create a fresh new board and in scene. 

---
### Virus: ### 


Testing the Virus as a component, and the features within Virus as individual components involved changing parameters in Virus, and examining that the changes behaved as expected. Virus contains the parameters for how the disease behaves, like the infection rate, death rate, rate of travel etc, so to test that these features worked as intended we modified the values individually one at a time and observed that they had the expected impact on the simulation. This involved using print statements to examine the frequencies (increased travel parameter resulted in more flights numerically), and by examining the changes displayed in the GUI. It was easy to see for example, when we change the death rate, the simulation behaves differently, and when we increase the infection rate, more people get infected quicker. This same idea was applied to all components in Virus.


---
### BoardUI: ###


This program is a GUI singleton to handle visualizing the simulation of the Board, and it has two main functions, which is drawPos and setInfectedColor. For the first function, we tested if the the function takes in a row and column of a Location and the color and draw a little square with that color representing that location on the Board. For the second function, we tested if the function takes in a Location, choosing the right color for that location, and draw it using drawPos. 

To test the first function, we use in a square board with easy to see size, and using the function draw the squares at the middle grid, and the edge grids with different colors.

To test the second function, we used the GUI to see if the program is working properly by using the set feature, which allows us to click on that location, assign a desired amount of infected in that location, to see if changing the amount will also change the color.


---
### ScenarioFileManager: ###


Test if the object of this class can load, save, delete, and search for scenarios file successfully.

We tested the save, delete, and search functionality by using them and checking the name and the number of files in the scenarios if the action done matched the changes in the name and number of files. 

To test the loading functionality, we do these steps with the help of the GUI:

1. Load a scenario
2. Run the simulation to make changes
3. Save the scenario
4. Load it again and see if the changes were kept


The error case is also tested to see if it behaves like expected. For example, we tested loading or deleting with a file that does not exist to see if they return the expected value.


---
### SetUp: ###


SetUp has a GUI and an internal functionality. We first tested if the GUI components are displayed as expected and test if the user can set the locations of airports with its level when clicking on the GUI map by checking the number of airports set and the level of each airport in the airport configuration file.
  
---
## System Testing - How the system is tested as a whole

When testing the system we ran the software as a whole and went through the steps that the user would experience when running it themselves, making sure the transitions between points are smooth and accurate. For GUI testing, we watched the program since these features are visual changes. When watching the GUI test of the system, we tested things like how the virus spreads visually, what numbers are displaying, if the borders between land and water noticeably different, do the numbers display correctly and are easy to read, do the buttons work like they should. When running through the system there were also print statements used to test the internal functionality. Test that covered all aspects of the program rather than just running the same thing over and over. Some tests used different starting points for the virus or used different save states, anything that would fully cover the entire capabilities of the system. When running through the system test, we also answered our own questions like, if these are the correct features we wanted, did we add any unintended features, does the system follow the original design and idea. The result of this helped us stay on our goal and not go for anything too big. 

---
## Regression Testing 

Each feature we implemented as a team was thought of as an addition or improvement on the current system and was done on it’s own branch. In this way, we were able to separate new features and test them individually to ensure that they did not break other features of the simulation, before we merged the new feature with our program. To make sure that a new feature doesn’t break old features, you need to test old features after you introduce a new one. For us, this meant that we had to examine how the program behaved before we introduced a new feature, so after we finished the new feature we could compare how the program behaves and ensure that old features were not broken. Because the features of our program aren’t all used at once, rather in succession or after a certain number of iterations, to test old features, we had to run a simulation from beginning to end, determining whether the simulation as a whole (including old features), behaved as expected before merging it with our main program. Our GUI was very helpful in facilitating these sorts of tests, as it’s essentially a visual representation of the summary of the program. It was easy to see whether the new feature you implemented broke the simulation and, for example, stopped the disease from spreading all together, or whether it made a nice addition that gels well with old features. 

## Acceptance Testing - How we determined whether features were accepted by users in user stories.
 
**User story 1 has been implemented to a certain extent**

The program was tested to see if it has a GUI to show the users the spread of the virus, and to allow users to change the attributes of the virus. This was tested through the GUI by changing checking the spread of the virus and checking if the channging the attributes would change the spread of the virus.

1. As a student I want to be able to see a simulation of a virus spreading so I can learn about it in an interesting and hands-on way.
```
    Elaboration: Users should be able to visually see the entire spread process, and some ways to modify some attributes of the virus that affects the spreading to make the learning process interesting and interactive. Thus, we need to to display the process visually and to display the attributes, which can be changed using the GUI.

    Constraints: The users must be able to see the visual representation clearly.

    Acceptance Test: Be able to gather real information from both the visual simulation and quantitative data.
```
**User story 1a has been implemented.**

This user story was proven to be met by testing the ease of use of the GUI for anyone. Use from outside consumers with little instruction proved the GUI was not too complicated even for a younger person.
This user story drove tests of readability of fonts and clearness in button functionality. It also drove tests of map display. Colors on the map were clear, familiar and sensible. This story drove testing on simulation run time. It required finding a balance of time that was not so long watching it was tedious, but not so fast nothing could be gained from watching the spread. This was also inspiration for a pause button. 

1a. As a first grader I want to play with the simulation in a fun way so that my short attention span and energetic behavior can be used on something entertaining.

```
    Elaboration: The User should be able to enjoy using the system from interacting with it. As buttons are pressed there should be noticeable changes to the simulation that excite the user. The simulation should also have a pleasing aesthetic to it with colors to understand in a simple way. The colors between land water and the virus should be easily noticeable for any age to understand.

    Constraints: The user should be able to click buttons and the overlay should be pleasing and simple to the eye.

    Acceptance test: The simulation uses colors that are visually appealing and easily understood. Buttons that control aspects of the simulation.
```

**User story 1b is under development**

This user story will be passed when a cure is visibly taken place on the GUI map view. The number of healthy people needs to be adjusted accurately as the cure is distributed. The number of infected should go down at the same rate as well. The cure should have a stronger effect in certain areas based on population and a wealth rating.

1b. As a biology student I want to place a cure into a pandemic and see how it can spread across the world to cure the virus.
    
```
    Elaboration: The user should be able to issue a cure for the already spreading virus. The user should easily understand where the cure is and how it interacts with the virus(curing it). As the virus spreads the user should see the rate at which the cure spreads and completely destroys the disease. The cure will be a different color and when it meets and will spread similar but not the same as the virus. When the virus and cure areas combine the virus will start going away.

    Constraints: The user should be able to understand the difference between land, water, the virus, and the cure.

    Acceptance test: See the cure curing the virus when it meets an area with the virus. See the rate at which the cure spreads compared to the virus.
```

**User story 2 is under development**

When finished, the features would be tested with us playing with our program. If we have fun with it through the interactive features, we know that there is enough amount of interaction or the interaction is interesting. 

2. As a bored person I want to interact with a program that helps me have fun so that I am entertained.

```
    Elaboration: User should be able to interact with the software sufficiently enough to have fun and entertain them. A user should have the tools to be creative with the simulation and explore ideas that are interesting to them. The user should also have access to a stimulating graphical interface which they find meaningful and fun. The user should be able to create both scenarios that are somewhat realistic and scenarios that are extreme and out of the ordinary.

    Constraints: None

    Acceptance Test: Allow users to interact with the simulation, if they are entertained, this user story would be accepted.
```

**User story 2a is under development**

2a. As a gamer I want to play a game with replayability so that I can have fun for a long time.

```
    Elaboration: User should be able to have fun with our simulation for a long period of time. Our simulation should not just be fun for one or two runs, but for several runs, where each run behaves differently than the next and the user is able to decide what kind of run they want. For example, the user should be able to explore simulations involving a range of strength of disease, ease of spread, priority on medical attention etc. This could involve customizing their own disease so they can try different combinations as well as several pre-set configurations.

    Constraints: None

    Acceptance Test: Allow users to interact with the simulation, assess how long they are entertained for.  
```
**User Story 3 is under development**

This user story will be passed once we are able to control the attributes of our disease/virus and how fast a cure can take effect. Virus attributes is done but factors like recovery rate is still in progress.   Also, taking that into account that we are still unsure if there are enough variables for health scientist, so we still need further development.

1. As a health scientist I want to control how a theoretical disease will spread so that I can spread knowledge and awareness of future potential diseases.

        Elaboration: Furthermore I would like to study and understand more in depth how the simulation works. More specifically to be able to fidget with the variables that can affect the spread of the disease either making it slower or faster. I would like to dictate the start of the diseases in order to compare and survey this theoretical and potential pandemic. To study how the disease spreads differently depending on the geological location. To ensure this is possible, our simulation will need to be scientifically accurate enough to be useful to a scientist in some way.

        Constraints: User should have general knowledge on how to download and run a java program.

        Acceptance Test: See accurate changes in disease spread based on real world virus attributes and geological location.

**User story 3a is under development**

This user story will be passed when the disease spreads based on environmental attributes along with disease attributes. This story has driven tests of the GUI to make sure disease attributes are editable. Tests matching real world spreads to simulation spreads will show if spread is accurate. 

3a. As a health scientist, I want to have an accurate depiction and visualization of the world map as it goes through a pandemic; In order to make a presentation in front of my fellow health scientist.

```
    Elaboration: Furthermore I would like a accurate depiction of the world map and as the disease spreads throughout the world in order to be able to make a presentation to my colleagues and show them something “live”, If possible I would like to have the option to capture moments throughout the simulation.

    Constraints: None

    Acceptance Test: When a user runs the program they should be able to “capture moments in the simulation” and take a look at them afterwards, the user runs the program they should be promoted with an accurate world map and the disease.
```

**User story 3b has been implemented**

This user story has been proven by checking math equations by hand and getting expected numbers. 
This user story drove testing of variables and the accurate change of variables like healthy population, infected, dead and more.    

3b. As a health scientist, I want to have clear variables that change over elapsed time. Such as Number of Infected People, People remaining to be infected, in order to make mathematical calculations.

```
    Elaboration: I want to be able to study the change of the diseases to be able to use the numbers at my disposal. Not only that but a useful tool I could make use of would be a pause and a start button which will allow me to take pauses and write down whatever I may need to make my calculations.

    Constraints: None 
    
    Acceptance Test: When the user runs the program they should be able to pause the simulation and be able to resume. It may be possible but out of my experience. Our team and I will make future research in order to investigate how difficult this task may be.
```

**User story 4 has been implemented to a certain extent**

The program was tested that it would show the spread of the virus, how it spreads (travel to near locations, and travel through airports) through the GUI, which will be suitable for teachers to teach, but the option for making solutions to stop the spread has not been implemented.
After finished, the program will be tested by checking at the GUI to see if there are travels in near distance and long distance through airports, and checking if applying a solution through the GUI will result in a reduction of the virus visible through the GUI.

1. As a teacher I want to be able to present a simulation so that I can teach about the spread of a virus.
```
    Elaboration: User should be able to show the simulation to someone who hasn't seen it and demonstrate to them how a virus could spread throughout the world. They should be able to show what impacts the spread of disease, where a disease spreads best, what solutions can be implemented to stop the spread of disease etc. This will be facilitated by creating an in depth visualization, allowing to clearly and in detail, show how our disease spreads, to highlight the mechanics of disease spread, and features we implement impacting the spread such as weather, wealth etc.
    
    Constraints: None
    
    Acceptance Test: Allow teachers access to the simulation, receive feedback on how good of a teaching tool it is. If they are happy with its ability, the user story is accepted.
```
**User 4a story has been implemented**

This user story was proven to be met when the simulation could be paused through the GUI and restarted without noticeable lag. It was proven when iteration counter along with the GUI stopped incrementing. Data had to also be visible and accurate with the iteration the simulation was paused on.
This story drove testing of how the user would be able to control the GUI.

4a. As a teacher, I want to be able to pause, continue, and stop the process of the spread of virus whenever I want, so that I can pause and show my students what has just happened if necessary.
```
    Elaboration: Users should be able to pause the process whenever they want by pressing on a button on the GUI that is easy to see and press. They should also be able to pause with the press of a key so that they can quickly pause the spread if needed. At the same time, the users can also press that button again to continue the process.
    
    Constraints: none
    
    Acceptance Test: The users should be able to pause and continue the process whenever they want immediately without any lags or pauses of more than 1 second.
```
**User story 4b is under development**

This user story will be passed when the simulation speed can be changed through the GUI. Tests have been done on different sim speeds. These tests were “passed” when the simulation ran, gave understandable visual feedback, and did not skip over many iterations at once, at different speeds.  

4b. As a teacher, I want to be able change the speed at which the visual representation of the spreading is, so that I can skip through some unimportant parts of the spread, and get the important parts to show my students.
```
    Elaboration: Users should be able to fast forward in the spread of the virus by the amount of iterations or dates they want. This process should be done through a GUI box, which stores the amount of iterations or dates the users want to skip, and a button to skip the process with the amount in the box. The users should also be able to skip until they see the changes they want. This could be done through a button on the GUI. When the users press the button, the skipping process will happen, and when it is pressed again, the process will stop.
    
    Constraints: none
    
    Acceptance Test: The users should be able to slow down and speed up the representation of the spreading how much they want without any lags or pauses of more than 1 second.
```
**User story 5 has not been implemented**

It has not been done, but we will work on it and when done, we will check if we can understand the mechanism of the program through reading the comments.

5. As a Computer Scientist I want to run a simulation so I see and understand how a simulation functions.
```
    Elaboration: User, especially a computer scientist, should be able to run the simulation itself, then look at the source code and see how the simulation functions. This can be achieved by structuring our code in a way that is easy to understand and have meaningful documentation to further make it understandable. The user should also be able to change variables/parameters in the code to see directly how it changes a simulation.
    
    Constraints: User should have a general understanding of programming ie how functions, loops, arrays and objects work.
    
    Acceptance Test: Assess whether the code is easy to understand, and the ease of changing the simulation and seeing the change's impacts. We could present our code to a fellow computer scientist and get their feedback on how well they understand and are able to learn about simulations from our simulation.
```

**User story 6 is implemented to a certain extent**

The program has got the travel rate, the population density in each location so that the virus will have slightly different spreading in different locations. However, they are all hard coded, and cannot be changed through the GUI.
When finished, the program will be checked if it can set the travel rate, population through the GUI or some other means that does not require the understanding of code.

6. As a policy maker I want to be able to run simulation and observe my local area so I can assess the risk of my constituents.
```
    Elaboration: Users should be able to see how a virus will spread in their specific area. This will be based on accurate attributes of real world areas. Attributes like population, density, travel, infected nearby and more will allow for real world simulation. The simulation will need to be scientifically accurate enough to be of use to a policy maker, being able to predict the spread with a degree of realism.
    
    Constraints: User should have some general knowledge about a specific threat to their community.
    
    Acceptance Test: Real world individual locations are identifiable in a visual representation of the pandemic. Disease spreads in a specific location similar to a real world example.
```
**User story 6a has largely not been implemented.** 

A key component to satisfying this user story is having geographic locations in the simulation behaving differently based on their real-world properties and we have not implemented this yet. Every location is largely handled the same as every other location, aside from being an airport or not, and it’s row/column location. The row/column and relation with nearby land has some impact and might provide some insight on how locations might be affected differently, as islands like madagascar and remote locations in Africa are harder to infect than other locations. This has been tested by running several simulations with different initial states, and seeing how it evolves. Locations which are nearby major airports consistently experience higher infection rates, and thus more deaths, while other locations which don’t have nearby airports have to rely on short-range spread and get impacted significantly less than the rest of the world.


6a. As a local official I want to be able to gather information unique to my area of the world to decide how a pandemic should be dealt with on a local scale.
```
    Elaboration: Users should be able to at least basic data for some specific locations. This data should be available through the GUI and easy to find using either a menu system or the map. Data must be differentiable based on location and disease attributes.
    
    Constraints: A user must have some minimal geographical knowledge.
    
    Acceptance Test: When two seperate locations, both infected with the same disease, are chosen data must be different and accurate to those location attributes.
```

**User story 6b has largely been implemented.**

Our program supports being able to run a simulation of a global pandemic, and see it spread across the globe over water via plane and over land. Our program demonstrates how easily a disease can spread throughout the world, as travel is such a huge part of our lives, both long-distance and shorter-distance. The program also displays global information very well, allowing the user to tell both when the disease first begins and when it has a larger impact later on. We however have not implemented anything with political climate, financial markets, etc. The user could perhaps infer from the GUI showing the spread of disease that locations experiencing severe infection will have an impacted economy, and the stress of dealing with a global pandemic would have an impact on political climate on a worldwide scale. This has been tested by running several simulations with varying initializations. In every run of the program, the disease takes hold somewhere and is able to easily spread throughout the world via travel.

6b. As world leader I want to be able to see large scale reports and visualization of a pandemic on a global scale.
```
    Elaboration: Users should see a map that portrays the world to a usable degree of accuracy. International connections will be accounted for in the simulation. A pandemic has an effect on the Global political climate. Being able to predict changes in travel, trading, and global markets will allow Global Leaders to make necessary preparations and the most useful adjustments. Leaders should also be able to view pandemic statistics on a national scale. Data for both the world and many countries should be available through the GUI.
    
    Constraints: Basic knowledge about how global changes affect global politics.
    
    Acceptance Test: Global data should represent real world examples and data should be relevant to factors that contribute to global change.
```

**User story 7 has largely not been implemented.** 

Our program does not currently have any features directly related to money or the stock market. However, this simulation could very well demonstrate to a professional stock market investor that a threat of a worldwide pandemic is real, and can happen quickly. The expert could use his financial knowledge to make predictions, given our simulation, how a pandemic might affect the financial markets based on previous experience or theory. We have not yet implemented graphing quantities yet, but plan to in the future which would help the program accept this user story. We have tested this user story by running simulations, and observing the spread of disease, and impact it has on the world. Because the world is connected by travelers, the disease can quickly spread throughout the world, especially if no preventive measurements are taken. We can see this using our GUI, as the disease has no trouble finding its way throughout the world. 

7. As a professional stock market investor I want to be able to run a simulation of the spread of disease with in depth features related to money to plan for how I might change my strategy when considering the threat of disease spread.
```
    Elaboration: Users should be able to see how a global pandemic might affect the financial aspects of the world. Disease spread not only has an effect on health and safety, but also radically changes how people behave and spend their money. On what time scale might significant financial impacts be seen? How severe could the impact be? To help users do this we can add features related to money, such as the ability for the public to work (and make money), their confidence in being secure if they spend money, and trust in investors in the stock market. This would be a function of the amount of infected, especially in countries who play a large role in the economy such as the US or China.

    Constrains: None
    
    Acceptance Test: Run tests and graph quantities related to quantities vs number of infected and other attributes, assess whether it behaves as expected. Also consult experts on accuracy and obtain feedback.
``` 