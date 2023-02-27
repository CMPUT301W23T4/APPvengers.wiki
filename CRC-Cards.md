# Controller
## Scoring System
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Generate score                                               | Score tracker                                                |
| Get QR code contents                                         | scannable code                                               |


## Camera
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Take photos of locations                                     | Scannable Code                                               |
| View QR codes and barcodes                                   | Photo                                                        |


## QR Scanner
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Scan QR codes and barcodes                                   | User                                                         |
| Get content of scanned codes                                 | ScoreTracker                                                 |
|                                                              | Scannable Code                                               |
|                                                              | Camera                                                       |


## Owner
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Be user                                                      | User                                                         |
| Delete other users                                           | Score Tracker                                                |
| Delete QR codes                                              | Scannable code                                               |
| Delete photos                                                | Camera                                                       |
|                                                              | Authenticator                                                |
|                                                              | Code List                                                    |
|                                                              | Geolocation                                                  |


## User
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Scan QR/bar codes                                            | Map                                                          |
| Take photos of locations                                     | User List                                                    |
| View high score list                                         | Highscore List                                               |
| View map                                                     | Score Tracker                                                |
| Save user info                                               | Code List                                                    |
| Save scanned codes                                           | Scannable Code                                               |
| Save total score                                             | Camera                                                       |
| Be authenticated                                             | Authenticator                                                |
| See codes the user has scanned                               | Geolocation                                                  |
| See the number of codes scanned                              |                                                              |
| See the total user score                                     |                                                              |
| View other players' profiles                                 |                                                              |
| Check if others have scanned the same code                   |                                                              |
| Browse QR codes                                              |                                                              |


# Model
## Scannable Code
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Store a picture taken by the user                            | Camera                                                       |
| Store user comments                                          | User                                                         |
| Store a score from Score Tracker                             | Score Tracker                                                |
| Store Geolocation                                            | Geolocation                                                  |
|                                                              | Photo                                                        |


## Photo
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Contains image data of a location                            | Camera                                                       |
|                                                              | Scannable code                                               |


## Score Tracker
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Track the scores of codes on the account                     | User                                                         |
| Sort codes according to score                                | Scannable Code                                               |
| Show statistics                                              | Scoring system                                               |
| Remove codes                                                 |                                                              |


## Geolocation
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Determine the player's location                              | Map                                                          |
| Determine the location of other QR codes                     | Scannable Code                                               |
|                                                              | User                                                         |


# View
## QR Code View
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display QR code                                              | User                                                         |
| Display Score                                                | Scannable Code                                               |
| Display object photo                                         |                                                              |


## User Listview
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display all users                                            | User                                                         |
| Allow owner to delete users                                  | Score Tracker                                                |
|                                                              | User List View                                               |


## Highscore Listview
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display high scores                                          | User                                                         |
|                                                              | Score Tracker                                                |


## Photo View
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display photos taken                                         | User                                                         |
|                                                              | Camera                                                       |
|                                                              | Photo                                                        |


## Control Panel View
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display codes                                                | User                                                         |
| Have buttons to scan new code                                |                                                              |
| Have buttons to view user codes                              |                                                              |
| Search button                                                |                                                              |
| User profile button                                          |                                                              |
| Map button                                                   |                                                              |
| Show username, score, and rank                               |                                                              |


## QR Code Listview
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display codes and scores                                     | User                                                         |
|                                                              | Scannable Code                                               |
|                                                              | Score Tracker                                                |


## Welcome Screen View
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display text to welcome the user                             | User                                                         |
| Sign in button                                               | Authenticator                                                |
| Sign up button                                               |                                                              |


## Map View
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display map                                                  | User                                                         |
| Display Scannable Codes on the map                           | Map                                                          |
| Zoom in, zoom out                                            | Geolocation                                                  |
| Display Scanned codes                                        |                                                              |
| Display the user's current location (if enabled)             |                                                              |


## User Profile View
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display user profile                                         | User                                                         |


## User Listview
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Display Users                                                | User                                                         |
| Delete button (Owner only)                                   | User List                                                    |
| Open user profiles                                           |                                                              |


## Highscore Listview
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Show highest scoring codes across all users                  | User                                                         |
| Show the user's ranking                                      | Score Tracker                                                |


# Database
## User Data
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Store user data                                              | User                                                         |
| Retrieve data for a given user                               | User List View                                               |
|                                                              | QR Code List View                                            |
|                                                              | Highscore List                                               |
|                                                              | Code List                                                    |
|                                                              | Control Panel View                                           |
|                                                              | Authenticator                                                |
|                                                              | Owner                                                        |
|                                                              | User List                                                    |
|                                                              | Database                                                     |


## Upload
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Upload object photo                                          | User                                                         |
|                                                              | Photo                                                        |
|                                                              | Database                                                     |


## Authenticator
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Determine if a user is a player or owner                     | User                                                         |
| Knows current user id                                        | Owner                                                        |
|                                                              | Database                                                     |


## Database
|                       Responsibilities                       |                        Collaborators                         |
|--------------------------------------------------------------|--------------------------------------------------------------|
| Connect with an external database                            | User                                                         |
| Store and retrieve user data                                 | UserData                                                     |
|                                                              | Authenticator                                                |
|                                                              | Upload                                                       |


