**Index**

1. ~~[Rider Request Ride (for US 01.01.01)](#1)~~

2. [Current Requests (for US 01.02.01)](#2) Tentatively Completed. Must test/verify

3. ~~[Notification of Acceptance (for US 01.03.01)](#3)~~ **Tests not done yet**

4. ~~[Cancelling Requests (for US 01.04.01)](#4)~~

5. ~~[Contacting Driver (for US 01.05.01)](#5)~~

6. ~~[Estimate of Fare (for US 01.06.01)](#6)~~

7. ~~[Ride Completion Confirmation (for US 0.1.07.01)](#7)~~

8. ~~[Confirm Driver (for US 01.08.01)](#8)~~ **Tests not done yet**

9. ~~Description of the driver's vehicle. US 1.09.01~~

9. ~~[Request Status (for US 02.01.01)](#9)~~

10. ~~[User Profile (for US 03.01.01)](#10)~~

11. ~~[Edit Profile (for US 03.02.01)](#11)~~

12. ~~[Show Contact information (for US 03.03.01)](#12)~~

13. ~~[Searching Requests List(for US 04.01.01)](#13)~~

14. ~~[Searching Requests List(for US 04.02.01)](#14)~~

15. As a driver, I should be able to see the addresses of the requests. US 04.04.01

16. ~~As a driver, I should be able to search by address or nearby an address. US 04.05.01~~

15. ~~[Accepting Requests List(for US 05.01.01)](#15)~~ **Tests not done yet**

16. ~~[Accepting Requests List(for US 05.02.01)](#16)~~ **Tests not done yet**

17. ~~[Accepting Requests List(for US 05.03.01)](#17)~~

18. ~~[Accepting Requests List(for US 05.04.01)](#18)~~ **Tests not done yet**

19. [Offline Requests List Driver(for US 08.01.01)](#19) WIP

20. [Offline Requests List Rider(for US 08.02.01)](#20) WIP

21. [Offline Requests Rider(for US 08.03.01)](#21) WIP

22. [Offline Request Accept Driver(for US 08.04.01)](#22) WIP

23. ~~[Ride Location Rider(for US 10.01.01)](#23)~~

24. ~~[Ride Location Driver(for US 10.02.01)](#24)~~
***
 
**<a name="1"></a>1. Rider Request Ride (for US 01.01.01)**

**Actor(s):** A Rider

**Goal:** To request a ride between two locations

**Trigger:** A rider chooses to start a new request

**Precondition(s):** 

* A rider is logged in

**Postcondition(s):** 

* System confirms rider's choice 

* System records users request 

**Basic Flow:**

1. Rider selects request ride

2. System prompts user for pick-up locations

3. User enters pick-up location

4. System prompts user for drop-off location

5. User selects a drop-off location

**Exception:**

2.1 Rider enters location that doesn't exist

2.2 System warns user location doesn't exist

2.3 Return to 2

3.1 Rider enters location that doesn't exist

3.2 System warns user location doesn't exist

3.3 Return to 3

          
***

**<a name="2"></a>2. Current Requests (for US 01.02.01)**

**Actor(s):** A Rider

**Goal:** To look at all current request a rider has open.

**Trigger:** A rider selects to view open requests

**Precondition(s):** 

* A Rider is logged in

**Postcondition(s):**

* System displays all current requests
 
**Basic Flow:**

1. Rider selects option to view open requests

2. System displays all current open requests

***

**<a name="3"></a>3. Notification of Acceptance (for US 01.03.01)**

**Actor(s):** A Rider

**Goal(s):** To receive notification when a request has been accepted

**Trigger:** A rider's request has been accepted

**Precondition(s):** 

* A rider is logged into the system

* A rider is currently connected to the system 

* A rider has selected his pick-up and drop-off locations

**Postcondition(s):** 

* A rider confirms or rejects the request

**Basic Flow:**

1. Rider confirms their request.

2. System sends a notification to rider once one or more drivrs have accepted request

***

**<a name="4"></a>4. Cancelling Requests (for US 01.04.01)**

**Actor(s):** A Rider

**Goal:** To cancel a request

**Trigger:** A rider cancels a request

**Precondition(s):** 

* A rider is logged into the system

* Rider has at least one open request

**Postcondition(s):** 

* System removes request 

* A driver who confirmed request can no longer see request

**Basic Flow:**

1. Rider selects to see all open requests

2. System displays all open requests

3. Rider selects request they wish to cancel

4. System displays the selected request

5. Rider cancels request

6. System moves rider back to all open request

7. Cancelled request is no longer visible

***

**<a name="5"></a>5. Contacting Driver (for US 01.05.01)**

**Actor(s):** A Rider, A Driver

**Goal:** To contact a driver who has accepted request

**Trigger:** A rider selects driver's info

**Precondition(s):** 

* A rider is logged into the system

* A rider has at least one request

* At least one request has been accepted by a driver

**Postcondition(s):** 

* A rider talks to a driver

**Basic Flow:**

1. A rider selects an accepted request

2. System displays request

3. Rider selects driver who accepted request

4. System displays driver contact info

5. A rider presses on either the driver's phone number or email

6. If the rider pressed on the driver's phone number, then the system opens up a phone app with the driver's phone number dialed. If the rider pressed the the driver's email, then the system opens up an email app with the driver's email in the address bar. 

***

**<a name="6"></a>6. Estimate of Fare (for US 01.06.01)**

**Actor:** A Rider

**Goal:** To have an estimate of a fare to offer to driver

**Trigger:** Rider has selects pick up and drop off locations

**Precondition(s):** 

* A rider has selected pick up and drop off locations

* A rider is logged in

**Postcondition(s):**

* A rider confirms payment

**Basic Flow:**

1. System prompts user to confirm pick up and drop off location

2. Rider confirms

3. System displays estimate of fare to rider

***

**<a name="7"></a>7. Ride Completion Confirmation (for US 0.1.07.01)**

**Actor(s):** A Rider

**Goal:** To allow the rider to pay for the ride

**Trigger:** Rider presses button to complete ride

**Precondition(s):**

 * Rider is at location
 * Rider is logged in

**Postcondition(s):**

 * Payment is is processed
 * Rider is confirmed that the ride has been completed
 * Rider cannot complete ride a second time

**Basic Flow:**

1. Rider presses the button to complete ride

2. System displays a message confirming completion

3. Button to complete ride is no longer visible

________________________________________________________________________________________________________________________

**<a name="8"></a>8. Confirm Driver (for US 01.08.01)**

**Actor(s):** A Rider

**Goal:** Confirm the acceptance of a driver

**Trigger:** Rider presses button to view Drivers who have accepted the request

**Precondition(s):**

 * At least one Driver has accepted the request
 * User has received a notification that a Driver has accepted the request

**Postcondition(s):**

 * Once a driver has been confirmed, no more drivers can be confirmed


**Basic Flow:**

1. System displays a list of drivers who have accepted the ride request

2. User long-presses on the driver
 
3. System displays a contextual menu

4. user selects "confirm" to confirm the acceptance

5. system brings the rider to a different view

________________________________________________________________________________________________________________________

**<a name="9"></a>9. Request Status (for US 02.01.01)**

**Actor(s):** A Rider or Driver

**Goal:** To see the status of a request with which the user is involved in

**Trigger:** The Rider or Driver selects a request, and presses a button to view the status of the request. 

**Precondition(s):**

 * The user is logged
 * The Rider or Driver is involved in at least one request. 
 * The Rider or Driver is currently viewing the requests in which they are involved in.

**Postcondition(s):**

 * The status of the request is displayed. 


**Basic Flow:**

1. The user long-presses on a request.

2. The system displays a contextual menu

3. The user selects to see the request status

4. The system displays the request's status

________________________________________________________________________________________________________________________

**Completed by Storm**  

**<a name="10"></a>10. User Profile (for US 03.01.01)**

**Actor(s):** A User

**Goal:** Create a profile with a unique username and contact information

**Trigger:** The user presses on a button to create an account

**Precondition(s):**

 * The app is installed
 * The device is is connected to the internet

**Postcondition(s):**

 * The account has a unique username
 * The account saves the user's contact information
 * The user is logged into the account


**Basic Flow:**

1. The user presses on a button to create an account

2. The system displays text entry fields for the username, contact information

3. The user enters a username

4. The user enters their contact information

5. The user presses a button to confirm their account

**Exceptions:**


7.1. The user entered a username that's already in use

7.1.1 System displays error message

7.1.2 System redirects user to the username text field

7.2. The user didn't enter valid contact information 

7.2.1 System displays an error message

7.2.2 System redirects user to the contact information text field


________________________________________________________________________________________________________________________

**<a name="11"></a>11. Edit Profile (for US 03.02.01)**

**Actor(s):** A User

**Goal:** To edit contact information

**Trigger:** The user presses a button to edit their contact information

**Precondition(s):**

 * The user is logged into their account
 * The user can only edit their own contact information

**Postcondition(s):**

 * The new contact information is saved


**Basic Flow:**

1. The user presses a button to edit their contact information

2. The system displays the user's contact information in editable text fields

3. The user changes the contact information they wish to change

4. The user presses a button to confirm the changes

5. The System displays confirmation of changes

**Exceptions:**

4.1. The user didn't enter valid contact information 

4.2. The system displays an error message

4.3. The system redirects the user to the contact information text field

________________________________________________________________________________________________________________________

**<a name="12"></a>12. Show Contact information (for US 03.03.01)**

**Actor(s):** A User

**Goal:** To see the contact information of another user

**Trigger:** The user presses on another user's username

**Precondition(s):**

 * The user is logged in
 * Another user's username is displayed

**Postcondition(s):**

 * The contact information of the selected user is displayed

**Basic Flow:**

1. The user presses on another user's username

2. The system displays the selected user's contact information

________________________________________________________________________________________________________________________

**<a name="13"></a>13. Searching Requests List(for US 04.01.01)**

**Actor(s):** A Driver

**Goal:** To allow a Driver to browse and search for open requests by geo-location

**Trigger:** Driver clicks button to view list of open requests, and selects sort by geo-location

**Precondition(s):** 

* Driver has logged in
* There are users in the area that have open requests

**Postcondition(s):** 

* The driver is given a list of rides to be accepted sorted based on geo-location

**Basic Flow:**

1. Driver views open request(s) to pick up a rider 

2. Driver sorts open request(s) by geo-location

3. Driver views open request(s) sorted by geo-location

***

**<a name="14"></a>14. Searching Requests List(for US 04.02.01)**

**Actor(s):** A Driver

**Goal:** To allow a Driver to browse and search for open requests by keyword

**Trigger:** Driver clicks button to view list of open requests, and selects sort by keyword

**Precondition(s):** 

* Driver has logged in
* There are users in the area that have open requests

**Postcondition(s):** 

* The driver is given a list of rides to be accepted sorted based on a keyword

**Basic Flow:**

1. Driver views open request(s) to pick up a rider 

2. Driver selects sort open requests by keyword

3. Driver inputs a keyword

4. Driver views open request(s) sorted by keyword

**Exceptions:**

3.1 If a driver inputs a keyword that doesn't exist or is invalid, no matching results will be shown 

3.2 Driver is given a "no results" found message, and asked to search again
  _____________________________________________________________________________________________________________________

**<a name="15"></a>15. Accepting Requests List(for US 05.01.01)**

**Actor(s):** A Driver, a user

**Goal:** To allow a Driver to want to accept a request they agree with, and accept payment upon completion

**Trigger:** Driver clicks button to accept an open request

**Precondition(s):** 

* Driver has logged in
* There are users in the area that have open requests

**Postcondition(s):** 

* The driver has completed a ride, and has had the agreed upon funds transferred to his account

**Basic Flow:**

1. Driver views open request(s) to pick up a rider 

2. Driver selects an open request, and accepts it 

3. Driver picks up the User, and drives them to their destination 

4. Driver receives payment, and user is charged 
  _____________________________________________________________________________________________________________________

**<a name="16"></a>16. Accepting Requests List(for US 05.02.01)**

**Actor(s):** A Driver

**Goal:** To allow a Driver to view a list of rides that they have accepted, and are pending. As well as each request with its description, and locations.

**Trigger:** Driver clicks button to view accepted requests

**Precondition(s):** 

* Driver has logged in
* The driver has already accepted 1+ requests, and had them approved by the user

**Postcondition(s):** 

* The driver is viewing a list of all their pending rides, with description and location

**Basic Flow:**

1. Driver views their accepted requests

2. Driver sorts their requests by pending

**Exceptions:**

3. If the driver has not accepted any requests, and had them approved by a user, there will be no pending requests for them to view

***

**<a name="17"></a>17. Accepting Requests List(for US 05.03.01)**

**Actor(s):** A Driver

**Goal:** To allow a Driver to check the state of an accepted (on the part of the driver) ride. To view if a user has accepted a ride offered by a Driver

**Trigger:** Driver clicks button to view accepted requests

**Precondition(s):** 

* Driver has logged in
* The driver has already accepted 1+ request(s)

**Postcondition(s):** 

* The driver is viewing a list of all their pending rides, with user acceptance state displayed with each pending ride

**Basic Flow:**

1. Driver views their accepted requests

2. Driver sees state, along with description, and locations

**Exceptions:**

2.1 If the driver does not have any pending or completed requests, there will be none displayed, and therefore no user acceptance state visible

2.2 A "No rides accepted or completed" message will be displayed

***

**<a name="18"></a>18. Accepting Requests List(for US 05.04.01)**

**Actor(s):** A Driver, a User

**Goal:** To allow a Driver to be notified when one of their offered rides is accepted

**Trigger:** Rider confirms a ride acceptance by a driver

**Precondition(s):** 

* Driver has logged in
* Rider has logged in 
* The driver has already accepted a User's open request

**Postcondition(s):** 

* The driver has been notified that a user has accepted their request

**Basic Flow:**

1. Rider views open offers

2. Rider confirms acceptance from a Driver

3. Rider is notified of Driver's acceptance

**Exceptions:**

3. 

***
**<a name="19"></a>19. Offline Requests List Driver(for US 08.01.01):**

**Actor(s):** A Driver

**Goal:** To allow the driver to view accepted ride requests while that driver is offline.

**Trigger:** Driver clicks button to view list of requests

**Precondition(s):** 
* Driver has logged in
* The driver has already accepted a request while online 
* The driver goes offline.

**Postcondition(s):** 
* The driver is given a list of already accepted rides

**Basic Flow:**

1. Driver accepts request(s) to pick up a rider 

2. Driver receives confirmation they are to pick up rider

3. Driver goes offline (loses phone service etc.)

4. Driver clicks on button to view current accepted requests

5. A list of current requests is shown to driver

**Exceptions:**

5.1 If driver has not accepted any requests the list will not show requests offline
_____________________________________________________________________________________________________________________

**<a name="20"></a>20. Offline Requests List Rider(for US 08.02.01):**

**Actor(s):** A rider

**Goal:** To allow the rider to view requested rides while that rider is offline.

**Trigger:** Rider clicks button to view requested rides

**Precondition(s):** 
* Rider has logged in
* The rider has already made requests while offline
* The rider goes offline.

**Postcondition(s):** 
* The rider is given a list of requested rides

**Basic Flow:**

1. Rider sets pick up location and destination

2. Rider receives confirmation that a rider has accepted request

3. Rider goes offline (loses phone service etc.)

4. Rider clicks on button to view current requests

5. A list of current requests is shown to rider

**Exceptions:**

5.1 If rider has no current requests the list will be empty

_____________________________________________________________________________________________________________________

**<a name="21"></a>21. Offline Requests Rider(for US 08.03.01):**

**Actor(s):** A rider

**Goal:** To allow the rider to make requests offline which are sent once online

**Trigger:** Rider sets location and destination and clicks new request button

**Precondition(s):** 
* Rider has logged in

**Postcondition(s):** 
* Request is sent when user becomes online

**Basic Flow:**

1. Rider logs in when online

2. Rider goes offline

3. Rider sets pickup location and destination

4. Rider clicks on button to send new request

5. Request is stored to be sent when the user goes online

6. The user goes online and the request is automatically sent

**Exceptions:**

3.1 Rider must leave app on and authenticated to be able to make requests offline

3.2 If start app offline will not be able to login and make requests

4.1 No location or destination set 

4.2 user receives error message to set location or destination

_____________________________________________________________________________________________________________________


**<a name="22"></a>22. Offline Request Accept Driver(for US 08.04.01):**

**Actor(s):** A driver

**Goal:** To allow the driver to accept request while offline

**Trigger:** Driver picks a request to accept while offline and presses the accept button

**Precondition(s):** 
* Driver has logged in
* Driver has received a list of requests

**Postcondition(s):** 
* Acceptance is sent when the driver comes online

**Basic Flow:**

1. Driver logs in when online

2. Driver receives a list of requests

3. Driver goes offline

4. Driver clicks on button to accept request

5. Acceptance is stored to be sent when the driver goes online

6. The driver goes online and the acceptance is automatically sent

**Exceptions:**

3.1 Driver must leave app on and authenticated to be able to make requests offline

3.2 If start app offline will not be able to login and make requests

_____________________________________________________________________________________________________________________

**<a name="23"></a>23. Ride Location Rider(for US 10.01.01):**

**Actor(s):** A rider

**Goal:** To allow the rider to specify the start and end locations on a map for request

**Trigger:** Rider enters start and end location

**Precondition(s):** 
* Rider has logged in

**Postcondition(s):** 
* The start and end locations are displayed on the map

**Basic Flow:**

1. Rider logs in

2. Rider specifies the start location to be picked up by entering start address

3. Rider specifies destination by entering destination address

4. Start and destination are displayed on the map

**Exceptions:**

2.1 Location must be in area Ridr operates

2.2 Will be prompted to enter a valid location

3.1 Location must be in area Ridr operates

3.2 Will be prompted to enter a valid location

_____________________________________________________________________________________________________________________

**<a name="<a name="24"></a></a>24. Ride Location Driver(for US 10.02.01):**

**Actor(s):** A driver

**Goal:** To allow the driver to see the start and end locations for a request on the map

**Trigger:** Driver clicks on a request

**Precondition(s):** 
* Driver has logged in

**Postcondition(s):** 
* The start and end locations are displayed on the map

**Basic Flow:**

1. Driver logs in

2. Driver looks at the list of requests

3. Driver clicks on a request

4. Start and destination are displayed on the map of the new activity

**Exceptions:**

2.1 If there are no requests made the list of requests will be empty

_____________________________________________________________________________________________________________________