Welcome to the Restaurant Booking wiki!

Description: This is a mobile/tablet based restaurant reservation application. Customers make a reservation in a restaurant. The restaurant maintains a client/server app to log incoming customers and manage their tables.

Features: This app is utilized by the restaurant folks where they get the user's details such as Name, phone number, number of seats etc and makes the booking. If a table is available immediately a table is allocated to the user. Otherwise the customer is placed in a queue, and an SMS is sent to the user thanking him/her for the patience and they will be notified when a table is available. The customer can also make a booking through SMS. A series of questions will be asked from the customer to make the booking.Customers can cancel a reservation by sending an SMS to the designated number, the booking made by the customer will be cancelled from the database.Customers will receive a message when their table is ready.
Android UI Screens:
User Login(Screen 1) - In this case the users are the restaurant users who will be booking reservations for the customers. The user roles will be front desk/manager. Both these roles will be able to make a reservation. But only the manager will be able to view statistics of the reservations made on a given day.
Based on the user who has logged in the options available on the next screen will vary.
(Make a Reservation)Screen 2 - Customer information is entered and the table is booked for the customer. If a table is not available immediately, the customer is asked to wait and a message is fired to the customer's mobile number indicating the estimated wait time.
(Statistics)Screen 3 - This view is available only for a manager role. This screen lists the number if users who have logged in on that particular day.
(View Tables) Screen 4 - This screen displays the list of tables that is full with the designated customer name. When a customer leaves the table, the front desk clears the table on the app, this frees the table in the DB.
Server API:
Admin Route - Admin user details can be fed through Postman and their roles can be assigned.
Customer Route - A new customer is added to the customer table and a table is assigned.

Technology: This application needs a UI element and a server API. The UI element is build using Android and the server API is built using Node JS. The targeting database is MongoDB. The SMS gateway used will be the Twilio.

Database Schema: 
1. Admin Table - Columns(username,password,role)
2. Customer Table - Columns(User Name,Phone Number,Seats,Time Checked In,Time Checked Out, Time in Queue Check-in)
3. Reservation Table - Columns(User Name,Phone Number,Seats,Table Name,Duration)

Work Assignment Roles

Android Application - Developing screens, Reflecting responses appropriately on screens & firing events - Alay Chaniyara

Node JS - Inserting, updating and deleting records and scheduling messages to customers. - Durga Abayakumar





