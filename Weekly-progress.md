# Weeks 1-2
On weeks one and two we established our team of six members and decided on our roles in the team. Our team consists of a project leader, two pairs of programmers and a content operator. We also worked on our first ideas, evaluating the need and the possibility to create certain distributive systems. In conclusion we came to the idea of an asset tracker. Setup our work environment. 
## Team
* Artūrs Pesockis - Project Leader
* Ksenija Dobrovoļska - Programmer
* Artjoms Ivanovs - Programmer
* Maksims Vecenans - Programmer
* Niks Tamsons - Programmer
* Rūdolfs Grīnbergs - Github/Sakai operator
## Idea
Our idea is to create a Transport Tracker to track and manage moving assets like delivery trucks.
# Weeks 3-4
Started our development phase. Decided to use a firebase database because of the support the site provides to new projects. Our first programming pair was tasked to create a working android app that is able to send it's location data to our firebase database that is able to display the incoming coordinates. Also created a diagram that show the firebase authentication sequence.
### Android app
![](https://github.com/RTUhacker/educational-assets-tracker/blob/dev/APP%20Concept/Screenshot_1550649973.png)
### Displayed coordinates
![](https://github.com/RTUhacker/educational-assets-tracker/blob/dev/APP%20Concept/geolocation_DB_tracker.PNG)
### Authentication sequence
![](https://github.com/RTUhacker/educational-assets-tracker/blob/dev/APP%20Concept/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA.PNG)
# Weeks 5-6
After developing our database and android app the next programming pair was tasked to create a backend  for our distributive system using node.js. Our team was tasked to create a simple BPMN to show how our Distributive system will operate and communicate with our clients.
## Display Server

This server simulates the changing location of a set of vehicles given a
[GTFS](https://en.wikipedia.org/wiki/General_Transit_Feed_Specification)
schedule.

### Usage

The server has two dependencies, Google Maps APIs to query predicted travel
times using the [Directions API](https://developers.google.com/maps/documentation/directions/),
and [Firebase Realtime Database](https://firebase.google.com/docs/database/).

To authorize access to the Google Directions API, add a Google Maps API key in the following places:

* At the top of `generate_paths.js`
* At the top of `simulation.js`
* Near the top of `test/test.js`

Using the process outlined in
[Directions API: Get a Key](https://developers.google.com/maps/documentation/directions/get-api-key).

To authenticate to Firebase, populate the `serviceAccountKey.json` file using the
process outlined in
[Firebase Admin SDK setup](https://firebase.google.com/docs/admin/setup).

To configure which Firebase Realtime Database URL to use to communicate with
`display-client`, configure the `databaseURL` at the top of `main.js`.

To install library dependencies, use Node Package Manager.

```bash
npm install
```

To run the server, again use npm.

```bash
npm run main
```

### Testing

Please run the following to run the tests:

```bash
npm test
```

And generate a coverage report:

```bash
npm run coverage
```
### BPMN model
![](https://github.com/RTUhacker/educational-assets-tracker/blob/dev/Foto/BPMN.png)
# Weeks 7-8
Started our development of the map that will display the locations of our clients moving assets from our firebase database. We decided to use the map from the Maps JavaScript API with markers indicating the location of tracked vehicles.
# Week 9
Finished our display map development and put everything together creating our first aplha release version.