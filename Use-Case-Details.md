# Title - 1:
Watch Movies:

## Actor: 
User

## Scenario:
* Users can watch movies, but they would have to create an account first.
* if a user wants to watch A  movie first without creating an account first, they would get a notice, saying "create an account/login if u already have".

## Exception:
* Too many requests from users at a time which is not controllable for the server.
* User Input error.
* request from users that do not already exist on our server.

## Precondition:
1. Users can read and write English.
2. Users have electronic devices that support internet service.
3. Users have internet access.
4. user have knowledge on how to surf through a website where you can watch movies.
5. users are willing to provide their personal information and sign up and/or login.

## Postcondition:
### * Successful: 
Users can watch movies according to their own choice.
### * Unsuccessful: 
Users can watch movies but will get a notice to create an account and/or log in. 
### * Exception: 
request from users that do not already exist on our server.


# Title - 2:
Watch Movies:

## Actor: 
User

## Scenario:
* Users can watch TV series, but they would have to create an account first.
* if a user wants to watch A  TV series first without creating an account first, they would get a notice, saying "create an account/login if u already have".

## Exception:
* Too many requests from users at a time which is not controllable for the server.
* User Input error.
* request from users that do not already exist on our server.

## Precondition:
1. Users can read and write English.
2. Users have electronic devices that support internet service.
3. Users have internet access.
4. user have knowledge on how to surf through a website where you can watch TV series.
5. users are willing to provide their personal information and sign up and/or log in.

## Postcondition:
### * Successful: 
Users can watch TV series according to their own choice.
### * Unsuccessful: 
Users can watch TV series but will get a notice to create an account and/or log in. 
### * Exception: 
request from users that do not already exist on our server.


# Title - 3:
Browse

## Actor: 
User

## Scenario:
* Users can go through/search on our collection of movies and TV series without creating an account first.
* if a user likes our collection, he/she can create an account to watch them.
* Users can't watch our collection of movies and TV series without creating an account first.

## Exception:
* Too many requests from users at a time which is not controllable for the server.
* User Input error.
* request from users that do not already exist on our server.

## Precondition:
1. Users can read and write English.
2. Users have electronic devices that support internet service.
3. Users have internet access.
4. user have knowledge on how to surf through a website where you can watch TV series.

## Postcondition:
### * Successful: 
Users can find/like our movies and TV series collection, according to their own choice. then they can/will create an account. 
### * Unsuccessful: 
Users won't find/like our movies and TV series collection, according to their own choice. then they will leave our website for good.
### * Exception: 
request from users is invalid or do not already exist on our server.



# Title - 4:
sign up

## Actor: 
User

## Scenario:
1. users are willing to provide their personal information and create an account successfully.
2. users aren't willing to provide their personal information and leave without creating an account successfully.
3. the personal information the user provided is invalid. thus they won't be able to create an account successfully.
4. users are willing/able to pay and create an account successfully.
5. users aren't willing/able to pay. thus they won't be able to create an account successfully.
6. the payment information the user provided is invalid. thus they won't be able to create an account successfully.


## Exception:
* Too many requests from users at a time which is not controllable for the server.
* User put invalid personal information.
* User put invalid payment information.


## Precondition:
1. Users can read and write English.
2. Users have electronic devices that support internet service.
3. Users have internet access.
4. users are willing to provide their personal information.
5. users are willing/able to pay.


## Postcondition:
### * Successful: 
Users are able to create an account successfully.
### * Unsuccessful: 
Users aren't able to create an account successfully.
### * Exception: 
user provided invalid user information.



# Title - 5:
log in

## Actor: 
User, admin


## Scenario:
* admins can view the login page.
* Users can view the login page.

## Exception:
in case of new users who do not already have an account, the system will redirect them to the signup page.


## Precondition:
1. Users can read and write English.
2. Users have electronic devices that support internet service.
3. Users have internet access.
4. user have knowledge on how to surf through a website where you can watch movies and TV series.
5. users are willing to provide their personal information and already signed up.


## Postcondition:
### * Successful: 
Users and admins are able to log into their accounts successfully.
### * Unsuccessful: 
Users and admins aren't able to log into their accounts successfully either for entering wrong information or for they are new users without an account.
### * Exception: 
users/admins provided invalid username and/or password.



# Title - 6:
payment

## Actor: 
User

## Scenario:
1. users are willing/able to pay and create an account successfully.
2. users aren't willing/able to pay. thus they won't be able to create an account successfully.
3. the payment information the user provided is invalid. thus they won't be able to create an account successfully.

## Exception:
* Too many requests from users at a time which is not controllable for the server.
* User put invalid payment information.

## Precondition:
1. Users can read and write English.
2. Users have electronic devices that support internet service.
3. Users have internet access.
4. users are willing/able to pay.


## Postcondition:
### * Successful: 
Users are able to create an account successfully by doing the payment accordingly.
### * Unsuccessful: 
Users aren't able to create an account successfully by failing to do the payment accordingly.
### * Exception: 
user provided invalid payment information.


# Title - 7:
user review

## Actor: 
User

## Scenario:
1. users watched and liked our movies/TV series and left a positive review.
2. users watched and disliked our movies/TV series and left a negative review.
3. users watched but left without leaving a review.

## Exception:
* Too many requests from users at a time which is not controllable for the server.
* User Input error.

## Precondition:

1. Users can read and write English.
2. Users have electronic devices that support internet service.
3. Users have internet access.
4. user have knowledge on how to surf through a website where you can watch movies.
5. users are willing to provide their personal information and sign up and/or log in.



## Postcondition:
### * Successful: 
Users are able to leave a review successfully with being logged in.
### * Unsuccessful: 
Users aren't able to leave a review successfully because of not being logged in.
### * Exception: 
users provided invalid review.


 