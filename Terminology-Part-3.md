### Driver
This interface is the driver interface which include driver's method
### Driver home page
handle the event that drive search satisfied active requests.
### Show detail of selected active 
Show the detail of the selected requests and process the acceptance.
### Drive finish order
handle the event which is after driver arrive the destination.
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
### Sign Up
This activity is to create a new account include Phone number and User Name
### Set Password
This activity is to set password and store information to basement
### Log in
This activity is to log in with Username or phone number by password.It will depend on user type turn to different page.
### Order Complete
This activity is showed when the trip ends. Rider can see the origin and destination of the trip. Besides, he can also tip the driver
### Order info
When rider is waiting for the driver to pick up him, he can check more details about the trip.
### QR Code
This activity will generate a qrcode based on the fare of the trip. Rider can scan it.
### Rate Driver
At this step, rider can leave the comments for his trip and driver. He could also rate driver by pressing on good thumb or bad thumb. At last, the whole process of this trip is end.
### EditProfilePage
At this fragment, user can edit their profile information, and save the changes into the database.
### AddPaymentFragment
At this fragment, user can add the payment method into the payment collection.
### PaymentInformationFragment
At this fragment, user can view their payment information, like the cards they have added, card types, etc. User can also choose to click the button to jump to AddPaymentFragment to add fragment.
