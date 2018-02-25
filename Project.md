# Discover
Discover is an application that connects tourists to the local guides in a city. Tourists can browse the popular places in a city being anonymous and then if desired, can make a book request for a guide to make their tour memorable. Discover also allows the guides to register for a particular city and then accept the booking requests based on their availability. After the tour gets completed, both the parties are given a chance to review each other which help the future guides and tourists in making decisions whether to make or accept a booking. Discover uses Foursqaure API to get popular places for a particular city. 

## Problem Statement
When you are new to a city or visit a city as tourist. You always want to know about the popular places to explore. Also, sometimes it's great to have someone guide you throughout the new place. But it's hard to find a reliable guide or trust someone to make your experience at a place memorable. Tourists often fall prey to the guides working illegally and end up either paying more money or experiencing their worst dream.

## Proposed Solution
Discover is an application that solves the mentioned problem. It uses Foursquare's API, to get the results for places around a particular city, their description and their reviews and allows the users to find a place in a city that excites them and then view all the authentic guides who are willing to take them on a guided tour for that area of the city. Users can book/bid a guide for a particular location and wait for the guide to accept their request. 
Also, if someone is excited about the places in their city and have some free time during the week, they can earn some extra dollars by being a local guide. They just need to apply for a guide and wait for the admin to accept their application and that's it!

## Potential Human Users and their Goals
* **Admin** <br/>
Admin has the highest power of control for the application. They are incharge of everything from keeping a track of guides, users, reviews and bids/bookings. Admin can - <br/>
    * can view all the guides, their bookings, their reviews for the users
    * accept the applications of new guides, delete guides
    * view all tourists, their bookings, their reviews for the guides

* **Guide** <br/>
Guides are the users who will register as are experts for a particular city and after getting accepted by the admin. They can take bookings when they are available and help tourists have a memorable experience of the city. Guides can - <br/>
    * view their reviews
    * give reviews to the tourists who worked with them
    * accept the bookings based on their availability 
    * register as a guide for a particular city

* **Tourists** <br/>
Tourists are the normal people who want to explore the city and would like to hire a local expert who can make their experience in a new place memorable. Tourists can - <br/>
    * browse the application, search for places as *anonymous users*
    * can register if they would like to book a tour with a particular guide
    * can view the search results, list of guides
    * make a booking for multiple guides and select one based on the bid by a guide
    * review a guide based the experience they had with them

## Domain Objects
  * **Place** - <br/>
      A list of the places will be made available using API for a particular city searched by tourist
  
  * **Booking** - <br/>
      A tourist can create multiple booking with multiple guides for a city and a guide can accept a booking based on the availability

  * **Review/Rating** - <br/>
      Tourists can review a guide based on the experience they had with them. Also, a guide can review a tourist based on the same concept

## User Relations With Other Users
* **Admin** - <br/>
  * manages the guides (accept invitation, delete guides, etc.)
  * manages the tourists (delete tourists, view their bookings etc.)
  * admin can add more admins

* **Guide** - <br/>
  * guides get booked by a tourist
  * is managed (accept invitation, delete guides, etc.) by the admin
  * is reviewed by tourist

* **Tourist** - <br/>
  * makes a booking with a guide
  * is managed (delete users, view their bookings etc.) by the admin
  * is reviewed by guide

## User Relations With Domain Objects
* **Admin** - <br/>
  * can view all the reviews by tourists and guides
  * can view all the bookings by tourists

* **Guide** - <br/>
  * can sign up as an expert for all places inside a city
  * can create reviews (for tourists)
  * can accept a booking made by a user based on availability

* **Tourist** - <br/>
  * can create reviews (for guides)
  * can search/browse for places in a city
  * can make multiple bookings with multiple guides for place views

## Object Relations With Other Domain Objects
* **Place** - <br/>
  * Places have reviews but they are fetched from the API not from the application users
  * Each place can have multiple bookings

* **Booking** - <br/>
  * Booking can be made for a visit to a place (by a tourist)
  * Booking (Guide) can be reviewed/rated after it has been completed i.e after the visit date

* **Review/Rating** - <br/>
  * Each place will have reviews fetched from API
  * Reviews/Ratings will be given to the bookings (guides) after the visit date

## API Description and Use
* *[Foursquare Places API](https://developer.foursquare.com/docs/api/venues/explore)*
* *[Foursqaure Details API](https://developer.foursquare.com/docs/api/venues/details)*

When a user searches for popular places in a city. Foursquare's ```venue explore``` API is used to fetch the places and their data for a particular city. The response from this API endpoint is parsed and a list of popular places is shown to the user. When a user clicks one of the place, Foursquare's ```venue details``` API is called with the ID of that location and further details like place reviews and photos etc. are retrieved. 


