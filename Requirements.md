**Offline Requests (for US 08.01.01):**

**Actor(s):** A Ridr Driver

**Goal:** To allow the driver to view accepted ride requests while that driver is offline.

**Trigger:** Driver clicks button to view list of requests

**Precondition(s):** 
* The driver has already accepted a request while online 
* The driver goes offline.

**Postcondition(s):** 
* The driver is given a list of already accepted rides

**Basic Flow:**
* Driver accepts request(s) to pick up a rider
* Driver receives confirmation they are to pick up rider
* Driver goes offline (loses phone service etc.)
* Driver clicks on button to view current accepted requests
* A list of current requests is shown to driver

**Exceptions:**
* If driver has not accepted any requests the list will not show requests offline