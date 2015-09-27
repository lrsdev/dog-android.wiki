This page is intended to give a high level technical overview of the Android application's operation.

# First Run #
The application checks for the presence of a key in shared preferences, if it isn't present a first run setup is executed. The initial setup operation includes:
* Unzipping a packaged zip file containing application assets. (see assets)
* Setting up automatic synchronisation with the android framework. (see synchronisation)
* Quietly initiates an initial remote synchronisation.
* Adds a first_run key to shared preferences with false value.

# Map #
The MapFragment checks if the user is connected to a network. If not, a map is initialised using packaged map tiles. If the application can't ascertain the users location, or it is outside of the offline map's bounding box, the app will show an alert and the user will be centred in Dunedin, New Zealand. If the user is online, an online map will be initialised using MapBox's tile server. If user location is unobtainable, they will be automatically centred in Dunedin. Map Markers are populated from location information stored in the applications database, through a content provider. Clicking on a marker will open an activity detailing extra information for that location.

# Locations #
This is a RecyclerView using cards to display location information. Locations are ordered in ascending order by distance from user. SQLite lacks trigonometric functions, so locations are ordered by the basic manhatten formula which favours locations near the users axis, so this ordering is currently not perfect.

# Reporting #



