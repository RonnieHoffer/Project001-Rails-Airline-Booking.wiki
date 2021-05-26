Welcome to the Project001-Rails-Airline-Booking wiki!

The complete proposal document, including the class relationship and attribute diagram, can be viewed at the following link:
[https://docs.google.com/document/d/1_3JXBSBO1pzAvYVpiQ6J1L7-d5AGKZEz/edit#heading=h.gjdgxs](https://docs.google.com/document/d/1_3JXBSBO1pzAvYVpiQ6J1L7-d5AGKZEz/edit#heading=h.gjdgxs)

The text of the document can be viewed below:

## Title Page
 
British Airways Flight Booking System
May 23, 2021

Ronnie Hoffer
Hoffer Software Enterprises Ltd.
Toronto, Canada


## Overview

The software described here allows passengers to create and manage their travel bookings on British Airways.  It also allows administrators to schedule the flights.


## User Stories: Passengers and Administrators

A user can:
1.	Create an account
2.	Change his/her password
3.	View the list of upcoming flights
4.	Search flights by attribute
5.	View details of an individual upcoming flight
6.	Book tickets for flights between, choosing any desired combination of available economy class, business class, and first class seats
7.	Choose a meal for each ticket in a booking
8.	View his/her flight bookings
9.	Modify a booking
10.	Cancel a booking

A user who is also an administrator can also:
1.	Add a flight
2.	Delete a flight
3.	Modify a flight
4.	View list of menu items
5.	View details of individual menu items
6.	Add menu items
7.	Remove menu items

For the purposes of this assignment, a user cannot choose specific seat(s) on the airplane.  Rather, the user can only choose the number of each type of seat (economy-, business-, and first-class.)

For the purpose of this assignment, an administrator cannot add or remove aircraft from the database, and cannot add or remove airports from the database.  Rather, the aircraft and airports will be added to the database using seeds when the application is installed on the airline’s computer system.

## Classes
The software has the following classes
User	Booking	Ticket
Flight	Aircraft	Menu_itm
Airports		
 
## Class Relationships
 
Class Relationships
A user can have multiple bookings.
A booking can belong to only one user.

A flight can have multiple bookings.
A booking can belong to only one flight.

A user can have multiple flights.
A flight can carry multiple users.

Therefore, User and Flight have a many-to-many relationship through Booking.

A booking can have multiple tickets.
A ticket can belong to only one booking.

A ticket can have one menu_item.
A menu_item can belong to multiple tickets.

An aircraft can be on multiple flights (though not simultaneously, of course).
A flight can only have one aircraft.

A flight can have one depart_airport.
A flight can have one arriv_airport.
An airport can be the depart_airport of multiple flights.
An airport can be the arriv_airport of multiple flights.

An aircraft can fly to and from many airports.
An airport can have many aircraft flying to and from it.

Therefore, Aircraft and Airport have a many-to-many relationship through Flight.



