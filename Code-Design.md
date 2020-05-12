
***

![Design-Diagram.png](https://i.postimg.cc/cHqQjwvw/Design-Diagram.png)

***

# Design Description

Our system is made up of several classes which perform different functions and facilitate different mechanics:
* Board - Engine for doing iterations, stores information about the world, simulation
* Location - Stores information about a specific location in the Board
* Virus - Represents the virus itself, it’s attributes determine the spread of disease
* Main - Run the simulation and visualize it. 
* SetUp - Set up the places on the map where the airports will be located.
* BoardUI - SIngleton. Handle the presentation of the Board.


---
### Board

The Board class makes up the bulk of the simulation itself. It has a 2D array which stores all of the Locations which make up simulation, with a specified dimension. Board holds onto global variables of relevance, like the total number of people infected, total number alive etc. Board’s methods facilitate the construction of the simulation such as setting up the land distribution, initial populations, airport locations and more. Board also contains the methods which drive the simulation itself, like increasing the infected population, spreading the disease on short and large scales, and eventually killing a proportion of the infected population, or having them recover and be immune. Board makes use of methods to keep track of totals both at a specific Location and at a global level. All of these methods to drive the simulation are wrapped up into one function, do_iter, which performs a single iteration of the simulation.

---
### Location

The smallest spatial unit of our simulation is represented by a Location. Each Location has attributes about the space itself, such as its position in the world, whether it is land or water, and whether it is an airport. Each location also stores information about the population at that location including the total starting population, number of infected, number healthy etc. During the simulation, Locations (driven by Board and Main), evolve, having its  population attributes modified by taking into account the Location’s neighbors, the Location’s current state and state of the disease itself. 

---
### BoardUI

The BoardUI class is a singleton class, which has a Canvas object as its attributes. There is a static double field called scale that will determine how big the visual representation will be. The constructor takes the rows and columns and make a Canvas object that is row * scale x column * scale. 
The BoardUI class has static function “initialize” takes in the number of rows and columns Board to initialize the singleton BoardUI class object. 
Board class has a 2D array as its word of simulation, and BoardUI visualizes each grid of that array. BoardUI has a static  function drawPos that takes a row and column position, calculates the position of that grid on Canvas of the singleton object, and draws a square with scale size at that position. 
BoardUI has a static function setInfectedColor, that takes in a Location and looks at the infected and healthy people at that location and sets the color respective to that amount of infected and healthy at the position of that Location on the map using drawPos.

---
### Virus

Virus class represents a virus. It has attributes which affect how the disease spreads such as the infection rate, death rate, recover rate etc.

---
### Main

Main class extends a Javafx Application class.
 +Construct a Board object and initializes the BoardUI singleton class to be used by Board object to visualize the Board. 
+ Add the Canvas field of the BoardUI singleton object into the primaryStage of the Javafx application for rendering. 
+ Have two modes: set up and run, which can be toggled with UI buttons setButton and startButton respectively. 
   * The set up mode will assign a particular amount of infection (can be changed through the TextField setAmountField) on a particular location of the Board object by clicking on the wanted location of the visual map of the Board. Main will also set up a EventHandler for the Canvas field of BoardUI singleton object for mouse clicks that will one setup mode, calculate the respective row and column of Board object of the clicked location, then call a function putInfection of Board object that takes in that row, column, and the amount from setAmountField to assign that amount to that location as well as visualizing it.
   * The run mode can only be entered when the application is not in the set up mode; this mode will start a thread that will run an iteration of the Board object until we click the respective button again to exit the mode. There is a simulating boolean field that controls if the thread should continue running. Clicking the start button will change the simulating from true to false or from false to true, which will determine the running of the thread.
 
---
### AirportConfigFileManager
A class to manage the airport config files:

+ The main functionalities of an object of this class are to load, delete, and save config files. 
    * Each function all takes the name of a config as a parameter. If the parameters are invalid (null, empty), they will throw IllegarArgumentException.
    * Load function: the function will return the content of the config file as a linked list of the lines read in the file. If the config file does not exist, load function will return an empty list.
    * Delete function: the function will return if the deletion is successful. If the config file does not exist, it will return false
    * Save function: 
        * Save function will also take as a parameter a LinkedList containing the locations that is set to have airports.
        * Each location in the parameter linked list will be stored as a line of the form "row col level" into a .txt file. The function will also return if the file was saved successfully.
+ The folder containing all of these files is “../config_files” folder. 

+ Has a static function that will return a GridPane object containing the GUI components to set airports through gui when displayed.
    * The function will take in an object that implements Returnable interface. The function returnToMain of that object will be called when the return button is pressed. 
    * The pane also set up an EventHandler for mouse click for the BoardUI Canvas object that:
         * Double left click: calculate the respective row and column of Board object of the clicked location of that clicked point and save it to a LinkedList of airports.
         * Double right click: If that location is in the LinkedList, remove it from the list.
         * These two actions will only work when the "Set Up" button is selected.

    * There will also be a TextField setAmountField which can be used to set the level of the chosen airport (stored in the cityLevel field of Location). The level will be used to determine how much travel will be made in this airport (10 means the most busy airport, and 1 is the least). 
    * The pane will have a GUI button to save the locations with airports into a file with the name in the TextField fileName (default is config). This is done by calling save function of an AirportConfigFileManager object with the name in the TextField fileName, and the linked list as mentioned above ("Double left click" part). 
---
### AirportSetting
The purpose of this class is to avoid having all GUI components in Main class. An object of this class will contain a new Scene object (new window) that will have GUI components to view, delete, and add new config files. 
* The list of config files is displayed using a ListView object. 
* The delete button will delete the one chosen (clicked on) in the ListView object.
* The add button will change the pane of this scene object to a GridPane created by the static function of AirportConfigFileManager, which will allow us to set and save airport locations. 
---
### GraphMaker
<p>
This class contains the functions in control of three line charts and one pie chart. The four functions control the style and data in the chart. Colors of the line are changed, data is added to the chart and a stage (window) is created when the function is called. JavaFx handles most of the formatting of the chart. Arrays in this class hold chart data as the simulation runs. Itermult array is always the x-axis for line graphs. How often data is collected into this array is in main class. resetGraph functions make sure the graph is cleared when a new simulation is started. </p>

---
### Returnable
The main goal of this interface is to enforce a rule for a Scene to go back to its original pane from a different pane while updating stuffs if necessary through the returnToMain function. 

For example, AirportSetting use this interface to allow its scene to go back to the pane showing config files with delete and add config buttons from the GridPane containing components that allows us to set and save new config. The function returnToMain implemented in AirportSetting will also update the list of configs in the ListView object.

