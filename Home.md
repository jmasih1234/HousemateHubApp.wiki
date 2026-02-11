# HouseHub 

Living with roommates can be challenging -- managing chores, payments, personal space, and schedules often becomes chaotic. HouseHub aims to solve this by providing a central hub where every roommate can stay informed. With HouseHub, users can view assigned chores, track household finances, see who will be home and when, leave notes, and stay organized—all in one place. It’s the ultimate tool for a smoother, more harmonious shared living experience.

## Pages 
### Home Page 
First page a client will view. This page consist of 6 different "Functions" (Think apps from an apple CarPlay). The functions will consist of a calendar/notes, chores, finances, availability, reserve a room, and a setting menu. Each of these "functions" will direct users to a different page where further information about that function reside. On the home page, the calendar/notes should be updated and readable from strictly the home page. 

### Calendar 

The calendar serves a place for roommates to leave important information. For example, if your household has a plumber coming over at noon, the home page should clearly indicate that today at 2pm, there is a plumber coming over. From within the Calendar tab, there needs to be a way to create events. Once a user clicks onto the calendar from the home page, you should be directed to an area where you can add an event[Date,Time,Description]. Once added, ideally the calendar should display events from today AND tomorrow when a user is inside of the home page. 

### Chores

This page serves to assign certain roommates to their respective cleaning chores. For example, if there are roommates a,b,c,d and areas x,y,z to clean, the page will indicate a->x, b->y, c->z, and d-> null. Say your household cleans weekly, every week the chores page will update and show the next cleaning assignments. For example, if above was your cleaning rotation for week 1, the cleaning responsibilities for week 2 would now become d->x, a->y, b->z, c->null. Within this page, if a user has NOT completed their task, their name paired with their chore should highlight red, once a user has completed their task, the name paired with chore should highlight green which is set from a "completed" option they can click. This page should also represent a dishwasher and trash icon, same idea where if a user is on the dishwasher and/or trash, the chore will remain red until completion, once completion, proceed to the next roommate within the list.

 ### Finances 

This page will serve as a place to see payments. This page will show household payment information such as current rent - 1600$ remaining, electricity - 56$ remaining. Within this page you will be able to see who has paid their fees, to provide easy organization on household payments. Within this page, you should be able to click on _"Create new Payment"_ and _"Contribute towards payment"_. **Create new payment** should take you to a screen where you input [Reason, Amount, Person and their responsibility OR a split between all selection (Amount/# of Roomates), additional notes]. Once completed this sends that information to the Finances main page. **Contribute towards payment** should be prompted alongside the payment within the main finances screen, when a user clicks on this screen, they are asked to provide [Name, Amount], and once completed their name will be highlighted green within that payment. 

### Availability 

This page should show you a table looking diagram with the rows being labeled with times, the columns being labeled with roomate names. This diagram will show _yellow_ to indicate roomate SHOULD not be home, _red_ to indicate roomate will NOT be home, and _green_ to indicate roomate WILL be home. Within this page, there should be an option to edit availability. This will take user to a form in which they can lay out availability. They can either toggle repeat weekly, which repeats the availability for every week, and if not, the availability will only be accounted for with days they select. 

### Reserve a room 

This page allows user to reserve a room. Same design as the availability, however now the columns are represented by rooms within the house. Once a room is "reserved" it should be highlighted RED within the table, and if you click onto it, should prompt a window which indicates WHO reserved the room, and WHY the room is reserved. 

### Settings 

The settings page will be to add living spaces (Useful for the cleaning and request a room), and add roommates (Useful to have information on each roommate for each option). There will be an "edit roommates" tab in which prompts user a way to delete a roommate, or to add a roommate using [Name]. The "Add Room" function will serve to either delete a room, add a room (Will take in [Room name, Should the room be assigned within chores, Should it be allowed to be reserved], and edit room (Allows the room to be selected/deselected into the cleaning rotation, or allow the room to be selected/deselected from the reserve a room feature). 
