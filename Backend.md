# Backend

### Overview

The Node.JS backend provides a means for telemetry and commands to flow between the frontend, database, and the ground station hardware. It provides a REST API for the frontend to send commands and a Websocket to push telemetry from the hardware to the frontend. All telemetry and commands can be stored in the MongoDB database for later analysis. The backend also provides any static content (HTML, JS, CSS files) needed by the frontend.

### REST API

The exposed API is a fairly standard REST API, mostly consisting of CRUD actions. The API conforms to Open API standards and the documentation for each endpoint can be found at the `/docs` endpoint. The definition for the documentation page is in the `docs/open_api.yml` file and should be updated any time a developer adds, deletes, or modifies an endpoint. The Open API specification can be found [here](https://swagger.io/specification/).

There are five main endpoints for the API: `/docs`, `/onboardconfig`, `/record`, `/ground`, `/command`. The docs endpoint just returns the documentation from the `open_api.yml` file. Onboard Config is meant to send commands that will modify the internal state of the aircraft (servo limits, PID constants, etc.). The Record endpoint provides a means to start, stop, and manage "recordings", which are database entries for flight replay. The Ground endpoint encapsulates any functions that interact directly with the ground station (USB connection settings, private keys, etc.). The Commands endpoint passes any HTTP requests with a command directly to the ground station hardware. It tacks on some basic metadata, like the time and packet number, and then forwards the request to the USB port.

### Views

The views folder currently only contains one HTML file with the home screen of the ground station. This is technically static content and should be under the `public/` folder but they've been separated for a reason. In the future, if we wish to dynamically render (inject data into the HTML files at runtime) anything then these can be easily converted into [EJS](https://ejs.co/) files to do so. The ground station is already configured to use EJS and will make the conversion incredibly easy. 

### Config

The config folder provides constant data and mini services for the ground station. The folder should almost be renamed to `services/` since it contains code for interacting with the database, setting up the USB connection, and initializing the Websocket. The database file creates the connection with the database and listens for any telemetry or commands to insert, if the user wishes to record the current session. The Websocket creates the WS connection and sends out any data from the USB port. The USB file is a bit more complicated since it must configure the connection, serialize and parse messages, and provide a way to simulate the USB connection if the server is run with `STUB_USB=true`. It also contains logic to auto-connect to the ground station hardware using the USB port's manufacturer name.

### Protocol Buffers

All outgoing commands and incoming telemetry are serialized using [Protocol Buffers](https://developers.google.com/protocol-buffers) using a custom protocol that can be found in the [Message repository](https://github.com/UWO-Aero-Design/message). This provides definitions for each message that can be sent. The `message/` folder contains the current version of the protocol. This is the `message_pb.js` file that is generated in the `dist/` folder on the Message repo.  

### Database Models

The database model for a recording is fairly simple and kept as abstract as possible. It contains some metadata, such as the name and location, followed by two arrays: one for outbound commands and one for incoming telemetry. This allows the database records to be used for any Aero Design vehicle. A future feature will allow these recordings to be exported into a CSV for further analysis.

### Static Content

All static content is contained in the `public/` folder and can be retrieved by the frontend by simply accessing the file as an endpoint (eg. `localhost:5000/js/main.js`).
