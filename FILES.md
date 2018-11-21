Here the models we're working with:

**HBF_Detail.gaml** - A close view into the Central Station area. Ideally, this model should represent the spatial movement of cruise passengers arriving by train, dropping off the luggage, and taking taxis and bus shuttles. Running parallel, people (not cruise passengers) arrive at the station and go to random destinations.

Currently, this model considers the following major species:

'entry_points' represent the platforms. Each row of 'entry_points' has an ID number. When the random number 

'coming_train' coincides with the platform ID, those entry points create 'people' and 'tourists'.

'people' they arrive by train and go to metro stations.

'tourists' they arrive by train and look for the drop-off area to leave the luggage. Once they find the area, the proceed to drop the luggage and take the bus shuttle.

'sprinters' they have a maximum capacity of luggage. When they're full, they leave and come back empty.

**Interactive_Move_Terminals_Test_1.gaml** - A test about how to interact while the simulation is running. People go from the Central Station to given destinations, which can be moved, copied or removed by clicking with the mouse. Ideally, this interaction should be transferred to CityScopes inputs. Instead of clicking, the interaction should be placing a Lego brick or taping a touch-table. After adapting the model to CityScopes, the code should be integrated in the model "HBF_Detail" to be able to move bus shuttles and drop-off areas.

**Multi-Level_Ready.gaml** - (not running) A general approach of the entire process. Ideally, this model is connected to "HBF_Detail". It is not necessarily spatial-based. This model should integrate input data about Cruise schedules, capacity of passengers and transport means stats (see Excel Files below) to generate output data, which would be used as input data in "HBF_Detail".

_____________________________________________________

Gama Model_case area.zip https://github.com/CityScope/CSL_Hamburg_HPA/files/2568262/Gama.Model_case.area.zip

Here the shapefile layers of the project area. https://github.com/CityScope/CSL_Hamburg_HPA/issues/2#issue-378782228

Here the input data to work with:

-Ship Schedules: contains the arrival and departure time of every ship until the end of the season 2019. (which terminal, capacity of passengers, size, speed, amount of sprinters running and percentage of people going to the train station).
#Ship Schedules.xlsx https://github.com/CityScope/CSL_Hamburg_HPA/files/2576619/Ship.Schedules.xlsx

-Terminal Timeline: contains data about inner terminal operations (amount of buses and taxis coming in and out, amount of people checkin in and out, waiting times, etc.)
#Terminal Timeline.xlsx https://github.com/CityScope/CSL_Hamburg_HPA/files/2576620/Terminal.Timeline.xlsx

-Passenger Behavior: contains data about passengers while they stay in the city. (transport means used to go to the terminal, overnights in hamburg, activities, and qualitative data).
#Passeger Behavior.xlsx https://github.com/CityScope/CSL_Hamburg_HPA/files/2576618/Passeger.Behavior.xlsx