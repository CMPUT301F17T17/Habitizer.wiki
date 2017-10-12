1. Add a Habit
2. View a Habit
3. Edit a Habit
4. Delete a Habit
5. View daily habit schedule
6. Add Habit Event to Habit
7. View Habit Event
8. Delete Habit Event
9. View profile
10. View Habit map
11. Follow participant
12. Accept follow request
13. View follows

***
1. Add a Habit
* title
  * [1,20] char
* reason
  * [0,30] char
* start date
* schedule
   * day of the week
***
2. View a Habit
* edit title, reason, schedule, start date
* view stats + regularity
* history (events)
***
3. Edit a Habit
* edit title, reason, schedule, start date
* view history (events)
***
4. Delete a Habit
* removes all history (?)
***
5. View daily habit schedule
***
6. Add Habit Event to Habit
* comment (op)
   * [0,20] char
* photo (op)
   * size < 65536 bytes (admin)
* location (op)
   * is current only (?)
* can do offline
   * syncs when connected
***
7. View Habit event
* edit comment, photo, location
* view history (changes)
***
8. Delete Habit Event
* removes all history(?)
***
9. View profile
* edit profile general information(?)
   * Name, portrait, signature, birthday, gender
* account security information(?)
   * password, security question
***
10. View Habit map
* from filtered list (?)
* recent
* following / own close by
   * 5 km
   * highlight among others
***
11. Follow participant
* Allow participant requests to follow other participants
***
12.Accept follow request
* Participant can agree or disagree 
13            | View follows
:-----------: | :----------------
Title         | View follows
Primary Actor | User
Goal          | Edit follows
Trigger       | Click on follows
Precondition  | want to edit follows, or go follows' mainpage
Postcondition | Follows edited(add or remove).
Basic Flow    | <ol><li>Click Follows Button in MainPage</li><li>Goes to a new page that display lists of follows in several pages.</li><li>User add or remove follows</li><li>User can click follows' portait to go to their mainpage</li><li>User click on the pull down menu</li></ol>
Exceptions    | <ul><li></li></ul>


### UC 01.01
Item          | Description
:-----------: | :----------------
Title         |   Add Mood Event
Primary Actor | User
Goal          | Add a mood event for the user
Trigger       | Click on add mood event button
Precondition  | Want to record a mood event
Postcondition | Mood event added and shows the date and time,  a required emotional state, optional trigger, and optional social situation. Emotional states has been chosen(anger, confusion, disgust, fear, happiness, sadness, shame, and surprise).
Basic Flow    | <ol><li>Click Add Button in MainPage</li><li>System start a new activity which allows user to input text, add pic, choose mood state, social situation, trigger and location.</li><li>User input text</li><li>User add picture</li><li>User click on the pull down menu</li><li>System shows the items in the pull down menu for user to choose</li><li>User choose a mood state given by the system</li><li>User click on the Social Situation pull down menu</li><li>System shows the social situation for user to choose</li><li>User choose a social situation</li><li>User input the trigger</li><li>User click on the Current Location Check Box Or User Click Choose A location On Map</li><li>System switch to a new activity which shows the map</li><li>User long tap to choose location</li><li>System save the location</li><li>User Click the Current Time CheckBox or set Time byself</li><li>System save the Time</li><li>User click on the ‘check’ button on the top right corner</li><li>System change the activity to the main activity and shows the current mood event of the user and most recent mood event of user's follow</li></ol>
Exceptions    | <ul><li>Can’t add mood event</li><li>The size of picture exceeds the limit</li></ul>
Related Use Cases | UC 02.01.01 & UC 02.02.01 & UC 02.03.01 & UC 02.04.01 
Related User Stories | US 01.01.01 & US 01.01.02 & US 02.04.01
Test Cases    | 

