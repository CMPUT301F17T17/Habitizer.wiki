1. Add a Habit
2. View a Habit
3. Edit a Habit
4. Delete a Habit
5. View Feed
6. Add Habit Event to Habit
7. View Habit Event
8. Delete Habit Event
9. See profile
10. Edit Profile
11. View Habit map
12. Follow participant
13. Handle follow request
14. View follows
15. Search Participant

***
1             | Add a Habit
:-----------: | :----------------
Use Case Name | AddHabit
US 01.01.01   | As a Participant, I want to be able to add a habit with a reason, frequency, start date, and rating.
Primary Actor | Participant
Goal          | To create a new Habit.
Trigger       | Participant selects the add new Habit option (plus button on Habits page).
Precondition  | Participant as a new habit in mind to track.
Postcondition | On success, participant sees the a new Habit on the Habits page.
Basic Flow    | <ol><li>Add New Habit page pops in.</li><li>Type out a Habit title and reason.</li><li>Select start date dropdown to add a date with the calender widget</li><li>Choose freqeuncy dropdown to select 1 or more days of the week from a pop up</li><li>Optionally choose an importance rating by clicking on the stars</li>Click ADD button to create the Habit<li>Participant is taken back to the Habits page</ol>
Exceptions    | <ol><li>Participant selects ADD with invalid title and/or reason (these are required)<ol><li>App displays an error message, returns to and remains on step 2 until the participant either fixes the error or cancels.</li><li>Error can be either for missing field or for too long value</li></ol></li><li>Participant selects ADD with start date and/or freqeuncy not chosen (these are required)<ol><li>App displays an error message, returns to and remains on step 3 or 4 until the participant either fixes the error or cancels.</li></ol></li></ol>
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
US 01.02.01   | As a Participant, I want to be able to view the details and history of a Habit I've made.
Primary Actor | Participant
Goal          | To view the details and (optionally) history of an already created Habit
Trigger       | Participant selects a habit from the habits page (anywhere except add event button) or a valid link from a Habit Event on any feed.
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
US 01.03.01   | As a Participant, I want to be able to edit a habit, changing the settings I made on creation. 
Primary Actor | Participant
Goal          | To edit any valid detail of personal Habits
Trigger       | Select any detail as listed in ViewHabit
Precondition  | Participant is viewing a Habit
Postcondition | The Habit detail(s) are edited and shown on the habit view page.
Basic Flow    | <ol><li>For title and reason, a text input field with OK and Cancel buttons pop in</li><li>For Calender and Frequency and rating, their customized input methods pop in</li><li>All of these have default values set as current values.</li></ol>
Exceptions    | <ol><li>Title/Reason is empty error, if Participant removes erases these and selects OK. There is an error message shown and Participant stays in the edit window until they input something or Cancel</li></ol>
Qualities | All edits are saved iff the OK confirmation is submitted, Everything is synced when Participant is online. Title and reason have limited input lengths, as per AddHabit.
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
US 01.04.01   | As a Participant, I want to be able to delete a Habit of mine, removing it from my Habit page. 
Primary Actor | Participant
Goal          | To Delete a Habit
Trigger       | View a Habit and select "Delete" button.
Precondition  | Participant know what Habit to delete and is viewing it.
Postcondition | On success, Habit page updated with that habit removed.
Basic Flow    | <ol><li>Participant Sees a confirmation for deleting.</li><li>Confirmation has option for deleting all Habit Events generated from this Habit.</li><li>Participant can submit OK to confirm or Cancel to go back to Habit view page.
Exceptions    | 
Qualities | Once Delete is selected, the Habit will be removed, Everything is synced when Participant is online.
Constraints | Cannot delete other participant habits (The button isn't there). If event's are also deleted, they are removed from offline memory, but synced only when online.
Includes |
Extends |
Related Artifacts | ViewHabit
Notes | Can we delete all events after deleting habits but not selecting option to remove events? ex. Remove Stray Events?
Open Issues |

***
5             | View Feed
:-----------: | :----------------
Use Case Name | ViewFeed
US 02.01.01   | As a Participant, I want to be able to see a list of my own Habits, and Habits of the people I follow. 
Primary Actor | Participant
Goal          | To get the desired list of habit events
Trigger       | Participant select "Feed" on top bar.
Precondition  | Participant wants to see their own daily feed, the cumulative feed from self, and following Participants, or a custom filtered feed
Postcondition | Participant sees the desired information
Basic Flow    | <ol><li>On the feed page, participant can use the search bar to filter events by their Habit title or comments.</li><li>Participant can select a habit corresponding to the event to filter by that habit.</li><li>Participant can also see the profile associated to the Event by selecting -> SeeProfile</li></li></ol>
Exceptions    |  
Qualities | Feed is synced for offline use when participant is online.
Constraints | Cannot filter or see profile (except own) while offline.
Includes |
Extends |
Related Artifacts | SeeProfile, ViewHabitEvent
Notes | 
Open Issues |
***
6             | Add Habit Event to Habit
:-----------: | :----------------
Use Case Name | AddHabitEvent
US 03.01.01   | As a Participant, I want to be able to add an instance of a Habit event for a Habit of mine.  
Primary Actor | Participant
Goal          | To add a new Habit event for a habit.
Trigger       | Participant slect add "new Habit event" option on any Habit.
Precondition  | Participant has just performed a habit and wants to log it.
Postcondition | Participant sees the Habit event on the feeds page.
Basic Flow    | <ol><li>Participant sees a new page with optional details to add.</li><li>Participant can submit the confirmation button and optionally:<li>Add a comment</li><li>Add a photo</li><li>Add current location</li></li><li>After confirmation, Participant is taken to their own feeds page. If cancelled, taken to the Habits page.</li></ol>
Exceptions    | <ol><li>No GPS error<li>Participant will be asked to turn on location on their device, and is kept on the AddHabitEvent page until location is available or location option is unchecked, or AddHabitEvent is cancelled</li></li><li>Photo too big error<li>If photo is bigger than max size, Participant is asked if they want to resize it to meet constraints. If Yes, then photo is resized and added, else, photo cannot be added</li></li></ol>
Qualities | Comment is limited and Participant cannot type in more than the constrained amount of characters. Location related to a google map location. Can do this offline, and the new event is synced once online.
Constraints | Photo size is limited to 65536 bytes. Comment has a 20 character limit. Location needs GPS to be enabled to work.
Includes |
Extends |
Related Artifacts |
Notes | Feature idea: sync location later?
Open Issues |
***
7             | View Habit event
:-----------: | :----------------
Use Case Name | ViewHabitEvent
US 03.02.01   | As a Participant, I want to be able to view and edit a Habit event of mine.
Primary Actor | Participant
Goal          | Participant can view more details and able to edit Habit event.
Trigger       | Participant choose a Habit event from Habit.
Precondition  | Participant logs in and know what Habit event they want to see, and there should have a Habit event.
Postcondition | The detail of the Habit event is displayed, and user can edit and delete own Habit event.
Basic Flow    | <ol><li>Participant choose a Habit event to view.</li><li>Go to a Habit event page and see all details of the Habit event including history.</li><li>The comment, photo and location can be edit if the Habit is created by the user.</ol>
Exceptions    | <ol><li>Comment exceeds the input length limit or the photo size exceeds the limit. There is an error message shown in the window</ol>
Qualities | All edits are saved iff the Save confirmation is clicked, Everything is synced when Participant is online. 
Constraints | Cannot edit Habit event of other participants' Habit event.
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
***
8             | Delete Habit Event
:-----------: | :----------------
Use Case Name | DeleteHabitEvent
US 03.03.01   | As a Participant, I want to be able to delete a Habit Event of mine, removing it from my history. 
Primary Actor | Participant
Goal          | Participant can delete the history of Habit event.
Trigger       | Able to delete history of Habit event by submitting "Delete" button.
Precondition  | Participant logs in and want to delete his history of Habit event.
Postcondition | All history of Habit event deleted.
Basic Flow    | <ol><li>Participant choose to delete all history of Habit event.</li><li>Go to a Habit event page.</li><li>Go to editing screen by submitting "Edit" button</li><li>Then click "Delete history" to delete all history of that Habit event.</li><li>Return to the viewing page of that Habit event</li></ol>
Exceptions    | <ol><li>Comment exceeds the input length limit or the photo size exceeds the limit. There is an error message shown in the window</ol>
Qualities | 
Constraints | Cannot delete Habit event of other participants' Habit event.
Includes |
Extends |
Related Artifacts |
Notes | 
Open Issues |
***
9             | See profile
:-----------: | :----------------
Use Case Name | SeeProfile
US 04.01.01   | As a Participant, I want to be able to see my own profile or the profile of another Participant. 
Primary Actor | Participant
Goal          | Participant can see his and other participants' profile which including personal information.
Trigger       | Clicking "Profile" to go to the profile page.
Precondition  | Participant logs in and want to see profile.
Postcondition | Participant see the details of profile.
Basic Flow    | <ol><li>Participant choose to see his profile or another Participant's profile.</li><li>Participant go to his or another Participant's mainpage and select "Profile" to go to profile page</li><li>The participant will see several information in the profile page including name, portrait, signature, birthday, and gender</li><li>For other participants, participant will see a dynamic follow status, and following status button</li></ol>
Exceptions    | 
Qualities | 
Constraints | Participant must be online to view Profile by other Participants. Participant cannot edit/delete Profile details by other Participants. It is impossible to load profile history while offline unless own profile.
Includes |
Extends |
Related Artifacts |EditProfile, FollowParticipant
Notes | 
Open Issues |
***
10            | Edit profile
:-----------: | :----------------
Use Case Name | EditProfile
US 04.02.01   | As a Participant, I want to be able to edit my own profile.  
Primary Actor | Participant
Goal          | Participant can edit his own profile which including personal information which including name, portrait, signature, birthday, and gender.
Trigger       | Selecting "Edit" in profile page.
Precondition  | Participant logs in and want to edit profile.
Postcondition | Participant edit and save the new information of profile.
Basic Flow    | <ol><li>Participant choose to edit his profile or someone's profile.</li><li>Participant go to his profile page and select "Edit" to go to edit page</li><li>The participant need to select "Save" button to save the changes.</li><li>Participant will automatically return to the viewing page of profile after clicking "Save".</ol>
Exceptions    | <ol><li>If portrait is too big, send an error message</li><li>An error message will be shown in window if Participant does not choose a gender.</ol>
Qualities | All edits are saved iff the Save confirmation is submitted, Everything is synced when Participant is online.
Constraints | <ol><li>The amount of character for the name is limited, participant cannot exceed the constrained amount of characters.</li><li> The size of picture for portrait is also limited.</li><li>The amount of character for the signature is limited, participant cannot exceed the constrained amount of characters.</li><li>Cannot edit profile of other participants'profile.</li></ol>.
Includes |
Extends |
Related Artifacts |View Profile
Notes | 
Open Issues |
***
11            | View Habit map
:-----------: | :----------------
Use Case Name | ViewHabitMap
US 05.01.01   | As a Participant, I want to see the Habit events of Participants within a 5km radius of me on a map. 
Primary Actor | Participant
Goal          | View habits by location.
Trigger       | Selecting "Habit Map" pull up on the bottom of Feed page.
Precondition  | participant is on Feeds page and optionally has some filters set.
Postcondition | The filtered list appears on the shown map
Basic Flow    | <ol><li>APP gets location of the participant.</li><li>Events that satisfied the filtered list are on in the map with user as the center</li><li>On the map page, click "nearby" to highlight all events on the filtered list withing 5 km.</li><li>Can view the habit event by clicking on it on the map -> ViewHabitEvent</li></li></ol>
Exceptions    | GPS offline: Error is shown and map is not opened.
Qualities | 
Constraints | Events without location do not appear on the map.
Includes |
Extends |
Related Artifacts | ViewFeed, SeeProfile
Notes | 
Open Issues |
***
12            | Request to Follow participant
:-----------: | :----------------
Use Case Name | RequestFollowParticipant
US 06.01.01   | As a Participant, I want to be able to request to follow another Participant. 
Primary Actor | Participant, recieving Participant
Goal          | Allow participant to request to follow other participants.
Trigger       | Selecting "Follow" when looking at a Participant's profile.
Precondition  | participant is on the profile of an unfollowed participant.
Postcondition | A request send to receiving participant, and the receiving participant has ability to approve or reject.
Basic Flow    | <ol><li>The APP sends a request to receiving participant.</li><li>The follow button is changed to "request sent"</li><li>Participant's request appears on the recieving participant's requests page</li><li>Also appears on the participant's sent Requests page</li><li>Participant is sent back to the previous social page</li></ol>
Exceptions    | 
Qualities | The follow button is dynamic in that it changes according to follow status
Constraints | 
Includes |
Extends |
Related Artifacts | SeeProfile, ViewFollows
Notes | 
Open Issues |

***
13            | Handle a follow request
:-----------: | :----------------
Use Case Name | HandleFollowRequest
US 06.02.01   | As a Participant, I want to be able to accept or reject a follow request from a requesting Participant. 
Primary Actor | Participant, Requesting Participant
Goal          | Allow participant to agree or disagree a follow request, and notify Requesting Participant of the result.
Trigger       | Social -> Requests -> submit "Approve" or "Reject" on any Participant.
Precondition  | participant has received a follow request notification.
Postcondition | follow request either approved or rejected, and depending on that, requesting participant can/not see participant's habit events.
Basic Flow    | <ol><li>A notification of follow request displayed.</li><li>Select "Approve" or "Reject" button to agree or disagree the follow request.</li><li>If approved, the receiving participant will be added into requesting participant following list, and requesting participant will be added into receiving participant follower list.</li><li>receiving participant's habit and habit event can be saw by requesting participant.</li><li>If rejected, removes the request.</li><li>Requesting participant has the reqeust removed from their sent requests page.</li></ol>
Exceptions    | 
Qualities | Adds exclusivity to who can see the participant's activity, and whose activities the participant can see
Constraints | 
Includes |
Extends |
Related Artifacts | SeeProfile
Notes | 
Open Issues |
***

14            | View follows
:-----------: | :----------------
Use Case Name | ViewFollows
US 06.03.01   | As a Participant, I want to see who I follow and who follows me. 
Primary Actor | Participant
Goal          | Look at a list following participants or participants the Participant follows
Trigger       | Select Social -> following/ followers
Precondition  | Participant wants to see the list of current connected Participants
Postcondition | Participant sees the desired list
Basic Flow    | <ol><li>Participant sees a list of other Participants</li><li>If on following list, User can see a drop down menu to:<ol><li>Unfollow, requires confirmation</li><li>See profile, -> SeeProfile</li></ol></li><li>If on follower, User can click one to see their profile, -> SeeProfile</li></ol>
Exceptions    | Offline error: cannot SeeProfile while offline.
Qualities | Unfollow will sync when connected. All feed by unfollowed user will be deleted from local offline feed.
Constraints | Cannot view profile offline.
Includes |
Extends |
Related Artifacts | SeeProfile
Notes | 
Open Issues |
***
15            | Search Participant
:-----------: | :----------------
Use Case Name | SearchParticipant
US 07.01.01   | As a Participant, I want to be able to search up another Participant by their username. 
Primary Actor | Participant
Goal          | Find a Participant
Trigger       | Submit "Social" button, type something on the bottom search bar, and press enter
Precondition  | Participant wants find another participant whether connected or not.
Postcondition | On success, Participant sees a list of participants matching the search.
Basic Flow    | <ol><li>Participant select any user in the list to do -> SeeProfile</li></ol>
Exceptions    | Disconnection error: If disconnected after search, cannot see profile, Participant is returned to previous Social page.
Qualities | Searched locally when offline, else searches from all Participants online.
Constraints | 
Includes |
Extends |
Related Artifacts | SeeProfile
Notes | 
Open Issues |