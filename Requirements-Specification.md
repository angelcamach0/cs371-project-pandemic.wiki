<h2>Requirements Specification for Pandemic Simulation</h2>

<h3>1. Introduction</h3>

<h4>1.1 Purpose of Product</h4>
<p>Our product simulates the spread of a virus across the earth to inform and entertain the user.</p>

<h4>1.2 Scope of Product</h4>
<p> The product includes interactive GUI that the user can use to change specific settings on the software. Things such as picking where the virus starts and controlling the rate at which it spreads will be controlled by the user. The software will display and image of the world and show the virus spreading. The product will contain different buttons to change how the simulation functions along with displaying different values like number of people infected and percent of people infected.

<h4>1.3 Acronyms, Abbreviations, Definitions</h4>
<p></p>

<h4>1.4 References</h4>
<p></p>

<h3>2. General Description of Product</h3>
<p>The product will display a simulation of a pandemic. The user will pick a starting position for the virus and the software will display the spread from that specified position. The software will display an image of the map of the earth with its seven continents and as certain areas are infected they change to a red color to show the infection. There are three colors for the infection, pink, red, and dark red. These colors represent how much of the area is infected, from lighter being less infected to darker being very infected. The system will continue until either the virus spreads completely or is cured or the user manually stops it.</p>

<h4>2.1 Context of Product</h4>
<p>The product will be ran on either desktop or laptop computers using java as the programming language along with javafx libraries and eclipse as the main IDE used throughout development.</p>

<h4>2.2 Domain Model with Description</h4>

![](https://i.imgur.com/99nXZmZ.png)

Each person can either exist as healthy, infected, recovered, or dead person. People are infected by the virus, and their condition is affected by the virus. People exist in locations, interacting with other people in that location and nearby their location. Locations hold people, and can be considered as having an airport which allows for long-range travel.

<h4>2.3 Product Functions (general)</h4>
<p>The product displays a map of the world and changes based on the spread of a virus. The virus starting position is chosen by the user and the virus will spread, showing a red color, from this area. The simulation will also display how many people are and infected, the percent of people infected, and time from when the virus started spreading. The simulation stops when the user manually cancels it or when the entire population is infected.

<h4>2.4 User Characteristics and Expectations</h4>
<p>Our user will be very varied from educational use with more focus on entertainment use.</p>

<h4>2.5 Constraints</h4>
<p>The product should be finished by the middle of May. The product must be enjoyable to the user. The product must have some scientific significance to it.</p>

<h4>2.6 Assumptions and Dependencies</h4>
<p>The system would require the users have Java Runtime Environment installed. It also needs javaFX module to be able to run.</p>

<h3>3. Functional Requirements</h3>
<ul>
<li> User shall be able to see the spread of a virus across the world.
<li> The user shall be able to see the different continents and how the virus spreads across the land and over water.
<li> The user shall be able to see the amount of people that have been infected throughout the simulation.
<li> When running, the simulations displays the amount of infected people with colors ranging from bright yellow to dark red.
<li> The user shall be able to pick the starting position of the virus and see how it spreads from that area.
<li> The User shall be able to view a graph showing how global values changed throughout the simulation
<li> The user should be able to change the speed at which the simulation runs.
<li> The user shall be able to change the attributes of the virus from the GUI.
<li> The user shall be able to pause the simulation, save it, and reload it later.
<li> The user shall be able to set the locations of airports throughout the world.
</ul>

<p>Link to user story page: <a href="https://github.com/NMSU-CS-Cook/cs371-project-pandemic/wiki/User-Stories">User Stories</a></p>

<h3>4. System and Non-functional Requirements</h3>
<ul>
<li> The simulation will always run an iteration each second and maintain that speed across all computers that meet the required hardware specifications.
<li> The User shall be able to understand how to change settings on user interface.
<li> The system will be visually appealing to the user
</ul>

<h4>4.1 External Interface Requirements (User,Hardware,Software,Communications)</h4>

<p>User Interface: A user interface so the users can interact with the program more intuitively.</p>
<ul>
<li> NF.4.1.0.: The user interface will show the number of infected, and uninfected.
<li> NF.4.1.1.: The user interface will have colors to distinguish between land, water, and virus.
<li> NF.4.1.2.: The user interface will display the attributes of the virus.
<li> NF.4.1.3.: The user interface will display the process of the spread of the virus  
</ul>

<h4>4.2 Performance Requirements</h4>
<p>Describe your product's performance needs. Then list specific requirements using item numbers as NF.4.2.X.</p>
<p>GUI performance requirements:</p>
<ul>
<li> NF.4.2.0: The transition between each iteration should not have any lags or pauses more than a second 
</ul>
<p>Functionality performence requirements:</p>
<ul>
<li> NF.4.2.1: Pausing the spread of the virus should not take more than one second after the pausing started.
<li> NF.4.2.2: Speeding up the spread process should not take more than one second after it has been started by the user. 
</ul>

<h4>4.3 Design Constraints</h4>
<p>Constraints in user capabilities:</p>
<ul>
<li> NF.4.3.0.: A user may not know how to run a Java program using the terminal.
<li> NF.4.3.1.: A user may not know how to use a terminal in general
<li> NF.4.3.2.: A user may not understand the GUI 
</ul>

<p>Constraints in the operating systems running the program:</p>
<ul>
<li> NF.4.3.3.: The program should be able to run on all common operating systems like Windows, MacOS, and Linux.
<li> NF.4.3.4.: Each operating system has a different way to run a program
</ul>

<h4>4.4 Quality Requirements</h4>
<p>Installation process quality:</p>
<ul>
<li>NF.4.4.0: The program should be easy to install and run. 
</ul>

<p>Good quality GUI:</p>
<ul>
<li> NF.4.4.1: The GUI should be easy-to-use
<li> NF.4.4.2: The map of the spread of virus should be expressive, and visually attractive to the user.
</ul>