Component Organization:
* `Root`
    * `App`
        * `NavBar`
        * `Routes`
        * `Footer`

The following routes are defined in the `Routes` component:
* `/`
    * `Home`
* `/login`
    * `LoginForm`
* `/signup`
    * `SignUpForm`
* `/users/:userId`
    * `UserProfile`
* `/users/:userId/bookings`
    * `BookingsIndex`
        * `BookingsIndexItem`
            * `CreateReviewForm`
* `/rentals`
    * `FilterMenu`
    * `RentalIndex`
        * `RentalIndexItem`
    * `Map`
* `/rentals/:rentalId`
    * `RentalShow`
        * `CreateBookingForm`
        * `Map`
        * `ReviewIndex`
            * `ReviewIndexItem`




