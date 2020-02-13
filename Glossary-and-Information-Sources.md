# Glossary #
A **User** interface represents the user of this app. It can be implemented by a Driver object and a Rider object. Each of them has a username.

A **Driver** object implements the User interface.

A **Rider** object implements the User interface.

A **Vehicle** object represents the vehicle that a driver uses. Each of them has a Vehicle Identification Number.

A **Request** object represents the request that the a user pulls in this app. Each of them contains a request ID, a driver object and a rider object, and some other attributes related to the request.

A **Bill** object represents the fare that a request makes after the request completed.

A **Map** object contains a fragment of the google map, and each location string of its related User object will be shown on this map fragment. The google map API will be used.

A **LoginAct** interface can be implemented by DriverLog and RiderLog.

A **DriverLog** asks the user to enter his/her username(email) to login to his/her specified driver home page.

A **RiderLog** asks the user to enter his/her username(email) to login to his/her specified rider home page.

A **SignAct** provides access for new users to sign up. It only has the function to sign up by email at this point.
 
A **** 


# Information Source #
...