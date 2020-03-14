### Driver
This interface is the driver interface which include driver's method

Driver home page:handle the event that drive search satisfied active requests.

Show detail of selected active: Show the detail of the selected requests and process the acceptance.

Drive finish order:handle the event which is after driver arrive the destination.

### Rider
This interface is the rider interface which include rider's method
### User
This object is user and contain the information of user.
### Database
This object provides the path of the database and download and upload data
### BaseActivity
This activity provides some basic functions for our app, like Google map, sidebar, build notification channel.
### HomePageActivity
This activity is the home page of rider. Rider can build request by searching locations.
### UCurreqeust
This activity is the next page of HomePageActivity. Rider can choose differnt car models and see the estimated fare for the request.
### RiderWaitAcceptRequest
This activity is the next page of UCurreqeust. Rider can see their current request and wait for a driver to accept it.
### DriverIsOnTheWay
This activity is showed when a request is accepted by a driver. Rider can see the driver's profile and make a phone call to the driver. Rider can also cancel the order before driver arrived.
