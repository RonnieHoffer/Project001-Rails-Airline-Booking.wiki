Welcome to the Project001-Rails-Airline-Booking wiki!

The complete proposal document, including the class relationship and attribute diagram, can be viewed at the following link:
[https://drive.google.com/file/d/1e6Xt0BoiHoTcos4AaJJWKo30JFR3sBpf/view?usp=sharing](https://drive.google.com/file/d/1e6Xt0BoiHoTcos4AaJJWKo30JFR3sBpf/view?usp=sharing)

  
 
British Airways Flight Booking System
May 30, 2021




Ronnie Hoffer
Hoffer Software Enterprises Ltd.
Toronto, Canada
Overview
The software described here allows passengers to create and manage their travel bookings on British Airways.  It also allows administrators to schedule the flights.
User Stories: Passengers and Administrators
A user can:
1.	Create an account
2.	Change his/her password
3.	View the list of upcoming flights
4.	Search flights by attribute
5.	View details of a specific upcoming flight
6.	Create a booking for a flight, which consists of
a.	any desired combination of the available seating classes (economy, business, and first class), and 
b.	the number of each of the four available meal types (meat, fish, dairy, and vegan), with the total number of meals equaling the total number of seats.
7.	View his/her flight bookings
8.	Modify a booking
9.	Cancel a booking
A user who is also an administrator can:
1.	Change his/her password
2.	View the list of upcoming flights
3.	Search flights by attribute
4.	View details of an specific upcoming flight
5.	Add a flight
6.	Delete a flight
7.	Modify a flight
For the purposes of this assignment, a user cannot choose specific seat(s) on the airplane.  Rather, the user can only choose the number of each type of seat (economy-, business-, and first-class.)
For the purpose of this assignment, an administrator cannot add or remove aircraft from the database, and cannot add or remove airports from the database.  Rather, the aircraft and airports will be added to the database using seeds when the application is installed on the airline’s computer system.
Classes
The software has the following classes
User	Booking	Airports
Flight	Aircraft	
 
Class Relationships and Attributes
 
Class Relationships
A user can have multiple bookings.
A booking can belong to only one user.

A flight can have multiple bookings.
A booking can belong to only one flight.

A user can have multiple flights.
A flight can carry multiple users.

Therefore, User and Flight have a many-to-many relationship through Booking.

An aircraft can be on multiple flights (though not simultaneously, of course).
A flight can only have one aircraft.

A flight can have one depart_airport.
A flight can have one arriv_airport.
An airport can be the depart_airport of multiple flights.
An airport can be the arriv_airport of multiple flights.

An aircraft can fly to and from many airports.
An airport can have many aircraft flying to and from it.

Therefore, Aircraft and Airport have a many-to-many relationship through Flight.

