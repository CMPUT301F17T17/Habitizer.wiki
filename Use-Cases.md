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
***
13            | View follows
:-----------: | :----------------
Title         | View follows
Primary Actor | User
Goal          | Edit follows
Trigger       | Click on follows
Precondition  | want to edit follows, or go follows' mainpage
Postcondition | Follows edited(add or remove) and and follows checked.
Basic Flow    | <ol><li>Click Follows Button in MainPage</li><li>Goes to a new page that display lists of follows in several pages.</li><li>User add or remove follows</li><li>User can click follows' portait to go to their mainpage</li><li>User click on the pull down menu</li></ol>
Exceptions    | 

