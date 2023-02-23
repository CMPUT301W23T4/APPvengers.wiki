|                                                            User                                                             ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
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
| browse QR codes                                              |                                                              |


|                                                       Scannable Code                                                        ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Have a picture taken by the user                             | Camera                                                       |
| Store user comments                                          | User                                                         |
| Get scored by Score Tracker                                  | Score Tracker                                                |
| Have Geolocation                                             | Geolocation                                                  |
| Be displayed on the map                                      | Photo                                                        |


|                                                             Map                                                             ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Show user location                                           | User                                                         |
| Show locations of scanned codes                              | Scannable Code                                               |
|                                                              | Geolocation                                                  |


|                                                         Geolocation                                                         ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Determine the player's location                              | Map                                                          |
| Determine the location of other QR codes                     | Scannable Code                                               |
|                                                              | User                                                         |


|                                                        QR Code View                                                         ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display QR code                                              | User                                                         |
| Display Score                                                | Scannable Code                                               |
| Be deleted by the owner                                      |                                                              |
| Have object photo                                            |                                                              |


|                                                           Camera                                                            ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Take photos of QR codes                                      | Scannable Code                                               |
| Take photos of locations                                     | Photo                                                        |


|                                                          User Data                                                          ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Store user data                                              | User                                                         |
| Retrieve data for a given user                               | User List View                                               |
|                                                              | QR Code List View                                            |
|                                                              | Highscore List                                               |
|                                                              | Code List                                                    |
|                                                              | Control Panel View                                           |
|                                                              | Authenticator                                                |
|                                                              | Owner                                                        |
|                                                              | User List                                                    |


|                                                            Photo                                                            ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Contains a picture of the scannable code or location         | Camera                                                       |
| Can be viewed by user                                        | Scannable code                                               |


|                                                          User List                                                          ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display all users                                            | User                                                         |
| Allow owner to delete users                                  | Score Tracker                                                |
|                                                              | User List View                                               |


|                                                         QR Scanner                                                          ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Scan QR codes                                                | User                                                         |
|                                                              | ScoreTracker                                                 |
|                                                              | Scannable Code                                               |
|                                                              | Camera                                                       |


|                                                            Owner                                                            ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Be user                                                      | User                                                         |
| Delete other users                                           | Score Tracker                                                |
| delete QR codes                                              | Scannable code                                               |
| Delete photos                                                | Camera                                                       |
|                                                              | Authenticator                                                |
|                                                              | Code List                                                    |
|                                                              | Geolocation                                                  |


|                                                       Highscore List                                                        ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display high scores                                          | User                                                         |
|                                                              | Score Tracker                                                |


|                                                       Scoring System                                                        ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Generate score                                               | Score tracker                                                |
| Get QR code contents                                         | scannable code                                               |


|                                                        Authenticator                                                        ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Determine if a user is a player or owner                     | User                                                         |
| Knows current user id                                        | Owner                                                        |


|                                                     Control Panel View                                                      ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display codes                                                | User                                                         |
| Have buttons to scan new code                                |                                                              |
| Have buttons to view user codes                              |                                                              |
| Search button                                                |                                                              |
| User profile button                                          |                                                              |
| Map button                                                   |                                                              |
| Show username, score, and rank                               |                                                              |


|                                                         Photo View                                                          ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display photos taken                                         | User                                                         |
|                                                              | Camera                                                       |
|                                                              | Photo                                                        |


|                                                     Welcome Screen View                                                     ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display text to welcome the user                             | User                                                         |
| Sign in button                                               | Authenticator                                                |
| Sign up button                                               |                                                              |


|                                                      QR Code List View                                                      ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display codes and scores                                     | User                                                         |
|                                                              | Scannable Code                                               |
|                                                              | Score Tracker                                                |


|                                                          Database                                                           ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Connect with an external database                            | User                                                         |
| Store and retrieve user data                                 | UserData                                                     |


|                                                          Map View                                                           ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display map                                                  | User                                                         |
| Display Scannable Codes on the map                           | Map                                                          |
| Zoom in, zoom out                                            | Geolocation                                                  |


|                                                     Highscore List View                                                     ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Show highest scoring codes across all users                  | User                                                         |
| Show the user's ranking                                      | Score Tracker                                                |


|                                                      User Profile View                                                      ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display user profile                                         | User                                                         |


|                                                       User List View                                                        ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Display Users                                                | User                                                         |
| Delete button (Owner only)                                   | User List                                                    |
| Open user profiles                                           |                                                              |


|                                                        Score Tracker                                                        ||
|--------------------------------------------------------------|--------------------------------------------------------------|
|                       Responsibilities                       |                        Collaborators                         |
| Track the scores of codes on the account                     | User                                                         |
| Sort codes according to score                                | Scannable Code                                               |
| Show statistics                                              | Scoring system                                               |
| Remove codes                                                 |                                                              |



![CRC Cards_page-0001](https://user-images.githubusercontent.com/116331877/218564745-6012a530-e6e6-47fe-b94c-846fadc48eb8.jpg)
![CRC Cards_page-0002](https://user-images.githubusercontent.com/116331877/218564877-116e0abf-b64d-4072-b741-808b54bd7e75.jpg)
![CRC Cards_page-0003](https://user-images.githubusercontent.com/116331877/218564901-6db5ed6b-bcb8-4f70-9fe0-f3f7a62a3abc.jpg)
![CRC Cards_page-0004](https://user-images.githubusercontent.com/116331877/218564920-2ddea9bc-6bb1-4023-bd8c-42775c0aade3.jpg)
![CRC Cards_page-0005](https://user-images.githubusercontent.com/116331877/218564939-f3afd2dc-7498-4fd1-96a0-29d87f35dec9.jpg)
![CRC Cards_page-0006](https://user-images.githubusercontent.com/116331877/218564977-99928a80-a8f5-4718-a4bf-073e233cebe1.jpg)