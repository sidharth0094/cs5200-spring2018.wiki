# Discover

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

## Relations With Other Users
* **Admin** - <br/>
  * manages the guides (accept invitation, delete, etc.)
  * manages the users (delete, view their bookings etc.)
  * highest authority amongst all user roles

* **Guide** - <br/>
  * guides gets hired by a tourist
  * is managed by the admin

* **Tourist** - <br/>
  * makes a booking with a guide
  * is managed by the admin

## Domain Objects



## Goals



## Relation With Domain Objects

## Relation With Other Domain Objects

## API Description and Use
