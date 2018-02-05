# Behavior
When first start the application the users will go to the home page including buttons to book or release a seat as below figure: 

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/home.png)

They can click one of the buttons, if the user does not login they will be redirected to login page - we use the identity entity framework to store the user data:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/login.png)

After they successfully log in they will be redirected to the specific page as below figure (book seat page here):

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/bookseat.png)

They can select one seat to book, the unique owner name and email are required for each seat:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/chooseseat.png)

After selecting a seat then click book button to submit the change:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/booked.png)

The booked seat will turn into red color:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/afterbooked.png)


# Entity
We use the entity framework as the data access, the application mainly includes four tables to store the seat booking data, they are 
* Meetups table - contains the location and time of the meet
* Seats table - contains the seat data including owner, transaction
* Transactions table - contains the transaction data of when and which seat the buyer has booked
* Owners table - contains the seat owner data

All of the entity class of them are in SeatBookingEntities.cs file, and their mapping relations are defined in SeatBookingContext.cs with fluent API, The data of them can be managed with visual studio Server Explorer as below image:
![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/server_explorer.png)

