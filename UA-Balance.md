# **UA Balance - Android**
Welcome to the code repo for UA Balance - Android.

## Display
**Main**
* The app "main" is called MainActivity.java
* The backend functionality (Controller, Database...) is instantiated here 
* Data communication between the fragments and the backend is done here

**Home**
* The Home screen code is implemented in Home.java, and the GUI done in the fragment_home.xml layout.
* To edit how the Home screen looks, change fragment_home.xml.  If you are adding any new elements, make sure to link them in the Home.java if you need to interact with them.

**Exercise**
* The Exercise screen code is implemented in Exercise.java, and the GUI done in the fragment_exercise.xml layout
* Behaviors of the exercise layout changes depending on the state of the controller. All actions should reflect a change in the controller.state
* The interface will always initialize to what the user has in their goals.

**History**
* The History screen code is implemented in History.java, and the GUI done in the fragment_history.xml layout
* The history screen should always have the past three weeks in the goal summary bubbles. All elements contained in this screen are in a ScrollView container 
* The history screen elements reference the local database through controller.getUser().getData().getHistory()

**Settings**
* The Settings screen code is implemented in Configs.java, and the GUI done in the fragment_settings.xml layout
* Local settings can be adjusted in the settings tab. Goal adjustments are done on the settings tab as well.

## Backend
**Controller.java**
* Contains the user
* Keeps track of state and chosen options

**Profile.java**
* The 'user', contains the voice generator, goals, settings, and data
* Reads and writes these settings to/from file

**VoiceGeneration.java**
* Contains the TTS engine, and methods to generate commands based on X duration - scaled by speed
* Stores the intro and outro commands

**Data.java**
* Contains the history data.  This data is a HashMap of an ArrayList of HashMaps, specifically: 
     `HashMap<String, ArrayList<HashMap<String, Int>`
* This class also reads/writes history data to/from file
* To add an online database to this class, choose your database style of choice (preferably a NoSQL one). Establish a connection to the database within the class parameters. Modify writeData() and readData() to source from the database connection instead of local history.


