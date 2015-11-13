User Guide

The simulator architecture consists of several modules that can be used together to create a driving study. The source code includes an example of how all these elements tie together to create a driving experiment. We will describe each and highlight functions that are useful for setting up an experimental design.

Car: The car module is responsible for the physics simulation of the car being driven, as well as the input provided by the user.
* isOffRoad(): Determine whether the car is still located on the road surface.
* steer(amount, dt, device): Steer the car to the left or right with a certain amount of force.

Road: The road module can generate the road topography, and provides functions to determine where traffic is in relation to the road.
* genPath(length, amplitude, randomSeed): Generate a road of a particular length and curvature.
* genVertices(): Build the geometry of the road after generating its path.
* getCenterDeviation(x, z): Get the shortest distance between the center of the car and the center of the road.

Traffic: Generates and simulates other traffic on the road. There are two types of traffic: dynamic traffic that reacts to the actions of the driver, and static traffic that does not.
* genStaticCars(n, driverSpeed, staticSpeed, duration, lane): Generates a group of static cars. These are spaced along the road such that the driver will overtake them within a specified duration, assuming a particular driving speed.
* addDynamicCarType(overtakePoint, generationChance, minimumRoom, generateDistance, jitterFactor): Define a car that will overtake the driver at a predefined point in relation to the next static car. The chance that this car is generated when a driver overtakes a static car can be adjusted, as can the distance behind the driver at which the car is generated. The car will only be generated if there is a minimum amount of distance between the driver and the next car.
* genDynamicCar(relativeDistance, distanceOffset): Generate a car that will overtake the driver when the driver closes in to a certain distance to the next static car.

Flow: A state machine that represents the experimental logic. This includes things such as the length and number of driving blocks, the content of instruction screens, and the presentation order of all these elements.
* getCondition(): Get the name of the current experimental condition.
* startNextState(car, traffic, renderer): Transition to the next state. Currently two types of states are supported: text screen or driving simulation.
* endState(car, traffic, renderer, window): Ends the current state by saving all the collected data to file and starting the next state.
* getScreenType(): Retrieve the type of the current screen.
* getScreenID(): Retrieve the ID of the current screen, which is its position number in the complete set of states.
* addTextState(textScreenName): Append a state that displays a particular predefined text screen.
* addDrivingState(conditionName, secondaryTask, duration): Append a state that runs the driving simulator for a specified amount of time, with the chosen secondary task.

Renderer: Draws the text screens and renders the simulator environment.
* drawText(): Draws a predefined text screen.
* drawSim(road, car, traffic, secondary): Renders the driving simulation.

Globals: Contains global variables and constant value used by the other modules.

DataCollector: Stores information according to a predefined data structure. The contents can be written out to a tab delimited text file.
* DataCollector(name, filename, dataColumns): Creates a custom database. Columns can be submitted as a list of text labels.
* addData(data, flushToFile): Adds a new row to the database. Data is submitted as a list of key value pairs, where keys must be present in the list of column names.
* writeOut(): Writes the data currently in the database out to file, and clears the database.

Task: The interface implemented by all secondary tasks.
* startTask(currentCondition, currentBlock): Starts the secondary task.
* stopTask(): Stops the secondary task.

RadioTask: One of the two included secondary tasks. There are two conditions. The first condition plays a sound clip during driving. The second condition aurally presents a multiple-choice question after each clip.
* pickConversation(): Randomly pick from the available conversation to play. When a conversation has been selected, it will be removed from the pool of available options.

TabletTask: The other secondary task included in the source code. Consists of an on-screen tablet that displays a transcription of an interview, presented at the same rate as the original audio. After each transcription segment a multiple-choice question is prompted on the tablet.
* pickConversation(): Randomly pick from the available conversation to play. When a conversation has been selected, it will be removed from the pool of available options.
