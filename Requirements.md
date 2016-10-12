**Offline Requests List Driver(for US 08.01.01):**

**Actor(s):** A Ridr Driver

**Goal:** To allow the driver to view accepted ride requests while that driver is offline.

**Trigger:** Driver clicks button to view list of requests

**Precondition(s):** 
* Driver has logged in as driver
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

5 If driver has not accepted any requests the list will not show requests offline
_____________________________________________________________________________________________________________________

**Offline Requests List Rider(for US 08.02.01):**

**Actor(s):** A rider

**Goal:** To allow the rider to view requested rides while that rider is offline.

**Trigger:** Rider clicks button to view requested rides

**Precondition(s):** 
* Rider has logged in as rider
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

5 If rider has no current requests the list will be empty

_____________________________________________________________________________________________________________________

**Offline Requests Rider(for US 08.03.01):**

**Actor(s):** A rider

**Goal:** To allow the rider to make requests offline which are sent once online

**Trigger:** Rider sets location and destination and clicks new request button

**Precondition(s):** 
* Rider has logged in as rider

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

3 Rider must leave app on and authenticated to be able to make requests offline

4 If no location or destination set user receives error message to set location or destination

_____________________________________________________________________________________________________________________


**Offline Request Accept Driver(for US 08.04.01):**

**Actor(s):** A driver

**Goal:** To allow the driver to accept request while offline

**Trigger:** Driver picks a request to accept while offline and presses the accept button

**Precondition(s):** 
* Driver has logged in as a driver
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

3 Driver must leave app on and authenticated to be able to make requests offline

_____________________________________________________________________________________________________________________