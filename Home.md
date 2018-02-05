# Behavior
When first starting the site the users will go to the home page including buttons to book or release seat as below figure: 

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/home.png)

they can click one of them, if the user does not login they will be redirected to the login page including register link, we use the identity entity framework to store the users' data:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/login.png)

after they successfully login the site they will be redirected to the page they want to go such as seat booking page as below figure:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/bookseat.png)

then they can select one or more seats to book, the unique owner name and email are required for each seat:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/chooseseat.png)

after selecting seats and giving the right owners and emails, the user can then click the book button to book these seats, of course, only four seats can be booked in one transaction:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/booked.png)

and the booked seats will turn into red color:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/afterbooked.png)


# Entity
We use the entity framework as the data access, the application mainly includes 4 tables(identity tables are not included) to store the seat booking data, they are 
* Meetups table - contains the location and time of the meet
* Seats table - contains the seat data including owner, transaction
* Transactions table - contains the transaction data of when and which seat the buyer has booked
* Owners table - contains the seat owner data

All of the entity class are in the SeatBookingEntities.cs file, and their mapping relations are defined in SeatBookingContext.cs with fluent API, the data of them can be managed with visual studio Server Explorer as below image:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/server_explorer.png)

