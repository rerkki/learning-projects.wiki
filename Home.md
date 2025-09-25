### Disclaimer: 
This repository contains IoT project examples;  

* Arduino folder contains examples for Arduino & GSM Shield (PubSub Client), ESP32 (Thingspeak Client) and Arduino MKR1000 (Thingspeak Client). 
* MQTT_Scripts folder contains a "Simple IoT Stack Example" project which demonstrates the use of MQTT protocol with Raspberry Pi and DHT sensors, MongoDB Atlas and additional NodeJS utility clients.

All are working examples, but I'm not a professional developer and my coding style is sometimes bad. Documentation and commenting is sparse but I will add more soon. Feel free to use the examples in any way you like.

# Simple IoT Stack Example
* Purpose: Project has been used as a demo in IoT Expert Course, July – August 2019, Espoo, Finland.
* Scope: To teach common IoT technologies and concepts by creating an IoT system from commonly used hardware (Raspberry Pi:s and DHT sensors), cloud environments (HiveMQ MQTT Broker, Heroku and Mongo Atlas) and a data analysis tool (R/R Studio).
* All required codes are in MQTT_Scripts folder.

## Structure
* Measurement layer consists of RPi nodes with DHT11 temp/humid sensors and Paho MQTT PubSub Client.
* A scheduler (mqtt_index) requests data, the request (index#) is copied into return topic. This way, the RPi nodes work synchronously and the data is easier to process afterwards.
* The mqtt_mongo client subscribes return topics and inserts the data to MongoDB.
* The mqtt_index and mqtt_mongo are NodeJS apps that run in a worker process in Heroku Cloud. A worker process, instead of web process, is required because the processes run as background processes.
* The stored data can be analyzed and visualized with R or other data analysis tools. Mongolite API provides an easy way to connect R to MongoDB Atlas. There's a small R script, mqtt_mongo_r, for this.

![](https://user-images.githubusercontent.com/25122113/63436674-c3dd1b80-c431-11e9-9731-7513e616c4df.PNG)

## Instructions
These instructions provide a rough guideline for deployment of the demo project. The deployment is quite straightforward, but you need to set up cloud environments (Mongo DB, Heroku) and to familiarize yourself with these before trying the deployment. The examples can also be deployed locally.
### Setting up MongoDB database for measurement data
* Create an account to MongoDB Atlas. Configure and test it according to instructions to see that you have access to the databases.
* Modify the mqtt_mongo.js code so that the _MongoClient.Connect_ function includes your username, password and database address. Both database and collection names must be _DHT_data_.

### Deployment of NodeJS Clients
* Create an account to Heroku.com.
* Clone the project folders with all contents to your computer.
* Requirements; npm and Git must be installed.
* Open terminal and browse to project folders.
* Execute all commands below (at each project folder separately): <p>
`>npm init` (to create Package.json) <p>
`>npm install mqtt --s` (do this for both mqtt_mongo and mqtt_index) <p>
`>npm install mongo --s` (do this for mqtt_mongo only) <p>
`>npm install` <p>
`>git add .` <p>
`>git commit –m “your comments here”` <p>
`>heroku login` <p>
`>heroku create` <p>
`>git push Heroku master` <p>
`>scale web=0 worker=1` <p>

You do not have to modify the _Package.JSON_ and the _Procfile files_, use these as they are. 
More detailed instructions on deployment can be found from Heroku Development Center; <p>
https://devcenter.heroku.com/articles/deploying-nodejs

### Setting up RPi nodes
* Setup DHT11 sensor to RPi according to the instructions found at the link below.
* Clone the RPi_node.py code to your Rpi and run it.
* Open Public MQTT Broker App from hivemq.com (link 2), connect to broker and subscribe topic DHT_data/#. If everything is OK, data in JSON format appears. This requires that mqtt_index.js has been successfully deployed and active.
* If all above has been done successfully, data will begin to flow to MongoDB database.
* More information; <p> http://www.circuitbasics.com/how-to-set-up-the-dht11-humidity-sensor-on-the-raspberry-pi/. <p>
http://www.hivemq.com/demos/websocket-client/
