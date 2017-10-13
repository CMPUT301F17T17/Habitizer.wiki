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
1             | Add a Habit
:-----------: | :----------------
Use Case Name | AddHabit
Primary Actor | Participant
Goal          | To create a new Habit.
Trigger       | User clicks the add new Habit option (plus button on Habits page).
Precondition  | Participant as a new habit in mind to track.
Postcondition | On success, participant sees the a new Habit on the Habits page.
Basic Flow    | <ol><li>Add New Habit page pops in.</li><li>Type out a Habit title and reason.</li><li>Click start date dropdown to add a date with the calender widget</li><li>Click freqeuncy dropdown to select 1 or more days of the week from a pop up</li><li>Optionally choose an importance rating by clicking on the stars</li>Click ADD button to create the Habit<li>Participant is taken back to the Habits page</ol>
Exceptions    | <ol><li>Participant clicks ADD with invalid title and/or reason (these are required)<ol><li>App displays an error message, returns to and remains on step 2 until the participant either fixes the error or cancels.</li><li>Error can be either for missing field or for too long value</li></ol></li><li>Participant clicks ADD with start date and/or freqeuncy not chosen (these are required)<ol><li>App displays an error message, returns to and remains on step 3 or 4 until the participant either fixes the error or cancels.</li></ol></li></ol>
Qualities | Date and frequency and rating have specialized input so as to not have wrong input, only missing. Title and reason have input fields with max length so as to not surpass limits (Displays a toast message).
Constraints | Title has a character limit of 20, and reason has a limit of 30.
Includes |
Extends |
Related Artifacts |
Notes | Ask about exact same title error.
Open Issues |
***
2             | View a Habit
:-----------: | :----------------
Use Case Name | ViewHabit
Primary Actor | Participant
Goal          | To view the details and (optionally) history of an already created Habit
Trigger       | Participant clicks on a habit from the habits page (anywhere except add event button) or a valid link from a Habit Event on any feed.
Precondition  | Participant wants to view one of their own or others' habits in detail.
Postcondition | On success, participant is taken to a page with the desired information.
Basic Flow    | <ol><li>App opens a page with the details:<ol><li>title</li><li>reason</li><li>start date in an easily readable format (ex: 13th Oct, 2017)</li><li>freqency in a series of 7 highlighed/not bubbles<ol><li>Bubbles are days of the week, (S)(M)(T)...</li><li>Some are colored to show that this habit is done on those days</li></ol></li><li>Rating, 5 stars are shown, greyed out as appropriate</li><li>Created by Me/[Participant name]</li></ol></li><li>Delete button</li><li>See history, clicking shows a filtered list if Habit Events with only this habit, by only this participant</li></ol>
Exceptions    | <ol><li>Offline loading error, shows error message, and doesn't change the current page</li></ol>
Qualities | While it is possible to view own Habits offline, viewing other Participants' habits from a preloaded feed while offline is not possible. 
Constraints | Participant must be online to view Habits by other Participants. Participant cannot edit/delete Habit details by other Participants. It is impossible to load Habit history while offline unless own habit.
Includes |
Extends |
Related Artifacts | EditHabit, DeleteHabit (These are only available when viewing a Habit)
Notes |
Open Issues |
***
3             | Edit a Habit
:-----------: | :----------------
Use Case Name | EditHabit
Primary Actor | Participant
Goal          | To edit any valid detail of personal Habits
Trigger       | Click on any detail as listed in ViewHabit
Precondition  | Participant is viewing a Habit
Postcondition | The Habit detail(s) are edited and shown on the habit view page.
Basic Flow    | <ol><li>For title and reason, a text input field with OK and Cancel buttons pop in</li><li>For Calender and Frequency and rating, their customized input methods pop in</li><li>All of these have default values set as current values.</li></ol>
Exceptions    | <ol><li>Title/Reason is empty error, if Participant removes erases these and clicks OK. There is an error message shown and Participant stays in the edit window until they input something or Cancel</li></ol>
Qualities | All edits are saved iff the OK confirmation is clicked, Everything is synced when Participant is online. Title and reason have limited input lengths, as per AddHabit.
Constraints | As stated in ViewHabit, cannot edit Habits of other Participants. Participant cannot edit the "Created by" and "Start date" details.
Includes |
Extends |
Related Artifacts | ViewHabit
Notes |
Open Issues |
***
4             | Delete a Habit
:-----------: | :----------------
Use Case Name | DeleteHabit
Primary Actor | Participant
Goal          | To Delete a Habit
Trigger       | View a Habit and click "Delete" button.
Precondition  | Participant know what Habit to delete and is viewing it.
Postcondition | On success, Habit page updated with that habit removed.
Basic Flow    | <ol><li>Participant Sees a confirmation for deleting.</li><li>Confirmation has option for deleting all Habit Events generated from this Habit.</li><li>Participant can click OK to confirm or Cancel to go back to Habit view page.
Exceptions    | 
Qualities | Once Delete is clicked, the Habit will be removed, Everything is synced when Participant is online.
Constraints | Cannot delete other participant habits (The button isn't there). If event's are also deleted, they are removed from offline memory, but synced only when online.
Includes |
Extends |
Related Artifacts | ViewHabit
Notes | Can we delete all events after deleting habits but not selecting option to remove events? ex. Remove Stray Events?
Open Issues |

***
5             | View daily habit schedule
:-----------: | :----------------
Use Case Name | View daily habit schedule
Primary Actor | Participant
Goal          | To see the daily habit schedule
Trigger       | Participant clicks "My Schedule" button to go to the schedule page.
Precondition  | Participant wants to check or edit his schedule.
Postcondition | Participant see the information of the schedule and update to the new version if he edited it.
Basic Flow    | <ol><li>Participant wants to see his schedule page or he wants to edit it.</li><li>Go to schedule page by clicking the button.</li><li>See the schedule information and edit it if participant wants by Clicking "Edit" button.</li><li>Participant needs to click "Save" button if he edited anything to update.</ol>
Exceptions    |  
Qualities | All edits are saved iff the Save confirmation is clicked, Everything is synced when Participant is online.
Constraints | 
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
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

6             | Add Habit Event to Habit
:-----------: | :----------------
Use Case Name | Add Habit Event to Habit
Primary Actor | Participant
Goal          | To add a new Habit event to a habit.
Trigger       | Participant clicks the add new Habit event option.
Precondition  | Optionally, Participant has some thoughts about the habit and has a photo related to it, also, participant may has specific location for it.
Postcondition | Participant has his Habit event related to his Habit probably with some comments, photos.
Basic Flow    | <ol><li>Participant choose a Habit.</li><li>Choose add a new Habit event option to open a new screen.</li><li>Add a new Habit event optionally add comments within 20 characters, photos and a location.</li><li>Participant click "Post" button to save the new Habit event.</li><li>Automatically return to the view screen of the new Habit event</ol>
Exceptions    | <ol><li>Comment exceeds the input length limit.The photo size exceeds the limit.And there will have a error message shown in window. </li></ol>
Qualities | All edits are saved iff the Save confirmation is clicked, Everything is synced when Participant is online. comment has limit input length, and photo has limit size.
Constraints | Comment must within 20 characters, and photo must within 65536 bytes. Cannot add Habit event of other participants' Habit.
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
***
7. View Habit event
* edit comment, photo, location
* view history (changes)
***
7             | View Habit event
:-----------: | :----------------
Use Case Name | View Habit event
Primary Actor | Participant
Goal          | Participant can view more details and able to edit Habit event.
Trigger       | Participant choose a Habit event from Habit.
Precondition  | Participant logs in and know what Habit event they want to see, and there should have a Habit event.
Postcondition | The detail of the Habit event is displayed, and user can edit and delete own Habit event.
Basic Flow    | <ol><li>Participant choose a Habit event to view.</li><li>Go to a Habit event page and see all details of the Habit event including history.</li><li>The comment, photo and location can be edit if the Habit is created by the user.</ol>
Exceptions    | <ol><li>Comment exceeds the input length limit.The photo size exceeds the limit.And there will have a error message shown in window. </li></ol>
Qualities | All edits are saved iff the Save confirmation is clicked, Everything is synced when Participant is online. 
Constraints | Cannot edit Habit event of other participants' Habit event.
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
***
8. Delete Habit Event
* removes all history(?)
***
8             | Delete Habit Event
:-----------: | :----------------
Use Case Name | Delete Habit Event
Primary Actor | Participant
Goal          | Participant can delete the history of Habit event.
Trigger       | Able to delete history of Habit event by clicking "Delete".
Precondition  | Participant logs in and want to delete his history of Habit event.
Postcondition | All history of Habit event deleted.
Basic Flow    | <ol><li>Participant choose to delete all history of Habit event.</li><li>Go to a Habit event page.</li><li>Go to editing screen by clicking "Edit" button</li><li>Then click "Delete history" to delete all history of that Habit event.</li><li>Return to the viewing page of that Habit event</li></ol>
Exceptions    | 
Qualities | Once Delete is clicked, the Habit event will be removed, Everything is synced when Participant is online.
Constraints | Cannot delete Habit event of other participants' Habit event.
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
***
9             | View profile
:-----------: | :----------------
Use Case Name | View profile
Primary Actor | Participant
Goal          | Participant can edit their profile including personal and security information.
Trigger       | Able to edit own profile by clicking "edit" button in profile page.
Precondition  | Participant logs in and want to edit his profile.
Postcondition | The profile have been edited and saved, then the Participant back to profile page automatically after clicking "Save" button.
Basic Flow    | <ol><li>Participant choose to update his profile.</li><li>Decide which information he wants to edit between personal information including name, portrait, signature, birthday, and gender which is not hidden,and the security information including password and security question which is hidden from everyone except the user himself.</li><li>Click "Edit" button to be able editing the information in profile.</li><li>The participant chooses to confirm his changes after editing by clicking "Save" button.</li><li>Participant return to the viewing screen of the profile page.</li></ol>
Exceptions    | An error message will show if name or gender is empty.
Qualities | All edits are saved iff the Save confirmation is clicked, Everything is synced when Participant is online.
Constraints | Cannot edit Profile of other participants' Profile.
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
***
10. View Habit map
* from filtered list (?)
* recent
* following / own close by
   * 5 km
   * highlight among others
***
10            | View Habit map
:-----------: | :----------------
Use Case Name | View Habit map
Primary Actor | Participant
Goal          | View other participants that recently logged in within 5km in the map.
Trigger       | Clicking "Habit Map" to see other participants.
Precondition  | participant logs in and APP gets his location, participant want to see if anyone nearby.
Postcondition | A list of participants highlighted in the map.
Basic Flow    | <ol><li>APP gets location of the participant.</li><li>Participant fills the filtered list.</li><li>Other participants who satisfied the filtered list within 5km are highlighted in the map</li></ol>
Exceptions    | 
Qualities | 
Constraints | 
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
***
11            | Follow participant
:-----------: | :----------------
Use Case Name | Follow participant
Primary Actor | Participant
Goal          | Allow participant requests to follow other participants.
Trigger       | Allow participant follow other participants by clicking "Follow".
Precondition  | participant logs in and know the user name of other participants that he wants to follow.
Postcondition | A request send to receiving participant, and the receiving participant has ability to approve or reject.
Basic Flow    | <ol><li>Requesting participant enter the username of receiving participant.</li><li>Click receiving participant's portrait and go to his mainpage that habit and habit event are hidden.</li><li>Click the "Follow" button.</li><li>The APP send request to receiving participant.</li></ol>
Exceptions    | 
Qualities | 
Constraints | 
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |

***
12            | Accept follow request
:-----------: | :----------------
Use Case Name | Accept follow request
Primary Actor | Participant
Goal          | Allow participant agree or disagree a follow request
Trigger       | Click on Approve or Reject in notification.
Precondition  | participant logs in and receives follow request notification.
Postcondition | follow request approved or rejected, and requesting participant cannot see receiving participant's habit and habit event.
Basic Flow    | <ol><li>A notification of follow request displayed.</li><li>Click "Approve" or "Reject" to agree or disagree the follow request.</li><li>If approved, the receiving participant will be added into requesting participant following list, and requesting participant will be added into receiving participant follower list.</li><li>If rejected, removes the request.</li><li>receiving participant's habit and habit event can be saw by requesting participant.</li></ol>
Exceptions    | 
Qualities | 
Constraints | 
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |

***
13            | View follows
:-----------: | :----------------
Title         | View follows
Primary Actor | Participant
Goal          | Edit follows
Trigger       | Click on follows
Precondition  | want to edit follows, or go follows' mainpage
Postcondition | Follows edited(add or remove) and follows checked.
Basic Flow    | <ol><li>Click Follows Button in MainPage</li><li>Goes to a new page that display lists of follows in several pages.</li><li>Participant add or remove follows</li><li>Participant can click follows' portait to go to their mainpage</li><li>Participant click on the pull down menu</li></ol>
Exceptions    | <ol><li>TEST</li></ol>
Qualities | 
Constraints | 
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
