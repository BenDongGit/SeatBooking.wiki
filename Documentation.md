# Behavior
When first starting the site, the users will go to the home page including buttons to book or release seats as below figure: 

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/home.png)

they can click one of them, if the user does not login they will be redirected to the login page including register link, we use the identity entity framework to store users' data:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/login.png)

after they successfully login the site they will be redirected to the page they want to go to such as seat booking page as below figure:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/bookseat.png)

then they can select one or more seats to book, the unique owner name and email are required for each seat, as below figure, after the user input the right owner name and the email and click add button, the seat will be selected:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/chooseseat.png)

after selecting seats and giving the right owners and emails, then the user can click the book button to book the seats they selected, of course, only four seats can be booked in one transaction:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/booked.png)

and the booked seats will turn into red color:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/afterbooked.png)

They can also go to the release page to release the seats they already booked, the similar behavior as booking seats, select the seats they want to release, and then click release button, the booked seats then will be released.

# Entity
We use the entity framework as the data access, the application mainly includes 4 tables(identity tables are not included) to store the seat booking data, they are 
* Meetups table - contains the location and time of the meet
* Seats table - contains the seat data including owner, transaction
* Transactions table - contains the transaction data when and which seat the buyer has booked
* Owners table - contains the seat owner data

All of the entity class are in the SeatBookingEntities.cs file, and their mapping relations are defined in SeatBookingContext.cs with fluent API, the data of them can be managed with visual studio Server Explorer as below image:

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/server_explorer.png)

If you want to modify the data structure you'd better change the entity class and the mapping relations, then use the entity framework migration feature to generate the new structure as you want.

# Something to claim
As you know, there's a table for meetups, but we have not release the feature/page to CRUD meetup although we already added the REST API to CR that, every available and valid seat should be contained in one meetup, which also means a meetup is required for each seat, so there's a problem why those seats can be booked when first running the site as there's no meetup available. Actually we create a default meetup at the beginning, please check **InitializeTestSeats** in SeatController method, but this does not make sense since later we'll have plenty of meetups to create, my advice is to expose the meetup CRUD feature in a page ASAP and then remove the **InitializeTestSeats**, the meetup can only be created by the administrator thus the meetup CRUD page or REST API should only be exposed to the administrator.

# REST API
The project is written in MVC framework, that means every action method could be regarded as REST API, they can be called as you want, but some action methods have authorize attribute which limits the API that can be called successfully only if the user is authorized. Although it's not convenient, my advice is to add it to all the action methods considering the security, and we can add the authorize data(mainly the user name and password) to HTTP request headers.

#### API Example
Below figure is an example for calling the API, the url is http://localhost:3258/seat/getallbookedseats?meetupid=16, the purpose of it is to get all booked seats for meetup which id is 16, and it is a HTTP GET request, the url format is base url + "/controller/action/query parameters" 

![](https://github.com/BenDongGit/SeatBooking/blob/master/SeatBookingSystem/SeatBookingSystem/Content/Images/api.png)


