The goal of the groundstation is to facilitate communication of data between the plane and the team on the ground. This year the groundstation is in the form of a web server which will hopefully allow multiple people to access the groundstation and make it mostly platform independant to give use greater flexibility during competition.

The groundstation is designed to act as a control panel kind of like [this](https://www.figma.com/file/gRoA8jV3LeExmYu9Q4T9Y6rf/Groundstation?node-id=0%3A1) (subject to change). Features have been split into independent components that can be added or removed as necessary. Current planned features include:

Map Display
* View plane location
* Altitude
* Latitude
* Longitude
* View location of target
* Latitude
* Longitude
* View flight path of plane
* View flight path of glider
* Save flight paths
* View drop zone
* Glider drop zone
* Glider target

Flight display (plane/glider)
* View location of plane
* Latitude
* Longitude
* Altitude
* View attitude of plane
* Pitch
* Roll
* Yaw
* View airspeed of plane
* View ground speed of plane
* View course deviation indicator
* View vertical speed of plane
* View heading indicator
* View rate of turn

Drop display
* View drop status
* View time of drop
* View location of drop
* Altitude
* Latitude
* Longitude
* View mechanical status
* Send drop command
* Send mechanical commands

Communications display
* Communication status
* Command log
* Command sending
* Command list
* Manage communication
* Initiate
* Close

Data display
* Save waypoints
* View waypoints
* View saved flight paths
* Download maps
* Current location (of groundstation)
* Save target location

Plane Status Display
* Power status

Client Manager
* Move and re-organize windows
* Resize windows
* Save layout
* Load layouts

Data processing
* Retrieve incoming data
* Process incoming data
* Save incoming data to database
* Load data from database


Most of these features aren't set in stone and can be changed up or dropped as we go, the only important things are knowing the planes location and being able to send commands to it.

Our stack looks like this
![Imgur](https://i.imgur.com/QCNqWWh.png)

Note that we do have a docker compose file so if you use docker setup should be fairly simple, just do docker-compose up in the root directory where the docker-compose.yml file is located.

The Vue framework is used on the frontend and the backend is written with Flask. Database uses SQLite (relational style database) which stores data in db files and doesn't require a database server. We're using RedisQueue and Celery for task management and also potentially using a Redis Cache so you may have to setup a Redis server down the line if you don't plan on using docker.

For now we have the frontend on port 8080 and the backend on port 5000 so you can access them using localhost:8080 or localhost:5000 in your browser. If you use docker this will all be set up for you, if not you'll have to set some environment variables for Flask if you're working on or need the backend (see the backend docker file).

