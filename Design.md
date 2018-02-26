## UML Diagram
![UML Diagram](https://image.ibb.co/gOmpAx/HW04.png) <br/>
If, you are unable to view the diagram, please click [here](https://drive.google.com/file/d/1a8PdFwJT5AdYjGU4obNeyM5oTewWwKo5/view) <br/>
This is the UML diagram for the entire system:
* The User roles have been described using generalization because all the three users have common attributes
* Tourist and Guide relations with bookings and reviews are shown using composition because if guide gets deleted or if tourist gets deleted, there is no point of keeping their bookings or reviews (given or received)
* An admin can add more admins therefore it is shown using self reference
* Reviews can be given by tourist to guide or vice versa therefore an enumeration data type ```Role``` has been used
* Tourist and City has many to many relationship which has been reified to one to many relationship. This will save the city searches made by a particular tourist to keep a track of which cities are getting more attention which will eventually lead to accepting more requests from the guides from those cities
* Any user needs an email, password, first name and last name to register. Apart from this, guides need to mention their tour price that can be updated later and a city they would like to be the guide for.
* A booking will have date the booking request was made, date for the tour guide, place id (which is collected from the API call) and an accepted column which gets true if request is accepted.
* There might be a case when some more attributes are required to be added to any of the objects or the users but currently the above mentioned fulfill the needs of the project.


## Admin Sequence Diagram
![Admin Sequence Diagram](https://image.ibb.co/e2Lucc/HW04a.png) <br/>
If, you are unable to view the diagram, please click [here](https://drive.google.com/file/d/14Ksvtg2Xuse2TviP_Zm6BvtfdFm2CYoE/view) <br/>
Admin sequence diagram shows the sequence of actions produced by the admin and the response by the other actors and the system:
* Admin can accept or reject the registration request by the guide based on certain factors like background, experience etc.
* Once accepted, admin can later delete a tourist or a user from the system if found to be malicious or spammy.

## Tourist & System-API Sequence Diagram
![Tourist Sequence Diagram](https://image.ibb.co/cPQucc/HW04b.png) <br/>
If, you are unable to view the diagram, please click [here](https://drive.google.com/file/d/15Qpy73IL6p_m7cBCrvM5y-o_WpDPNlHM/view) <br/>
Tourist & System-API sequence diagram provides the sequence of actions induced by the tourist  and the response by the system and the API:
* Tourists visit the website as anonymous users, search for places in a city and then view the details for places that excite them
* Tourists need to register or login before they can actually make a booking request
* Once finalised, tourists make a booking request to the system for a particular guide after viewing the guides available to guide the tour and system saves the request and waits for that guide to approve it
* Once booking request is approved by the guide, tourists rate the guide based on their experience. This happens after the date of the tour i.e after the tour gets completed.
 
 
## Guide Sequence Diagram
![Guide Sequence Diagram](https://image.ibb.co/nKKLHc/HW04c.png) <br/>
If, you are unable to view the diagram, please click [here](https://drive.google.com/file/d/1tHe8H5JyDzEAygFKfwNb483jZohQNsMu/view) <br/>
Guide sequence diagram shows the sequence of actions produced by the guide and the response by the other actors and the system
* Guide needs to register to the system before actually getting started working as a guide
* If rejected by the admin, guide can apply again.
* Once approved by the admin, guide will be shown in the search results for all the places of the city they selected to be the guide for. They can only be a guide for one city at a time.
* Once, tourist makes a booking request, it will be shown in the dashboard of the guide. Guide can approve or reject the request based on the availability. Once approved, tourist and guide both are notified by the system
* After the tour is completed, guides can review the tourists based on their experience with them

## Domain Objects and Users (Overall) Sequence Diagram
![Over all Sequence Diagram](https://image.ibb.co/cnOfHc/HW04d.png) <br/>
If, you are unable to view the diagram, please click [here](https://drive.google.com/file/d/193AFLUHbyr1FHG96p4Z_piYW51Tx5IYT/view) <br/>
This is an overall system diagram which tries to show the sequence of action and responses between all the actors and domain objects of the system. It describes all of the previously drawn diagrams in one picture including the domain objects actions and calls.
