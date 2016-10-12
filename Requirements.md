**Offline Requests Driver(for US 08.01.01):**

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

**Offline Requests Rider(for US 08.01.01):**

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