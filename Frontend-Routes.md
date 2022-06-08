Component Organization:
* `Root`
    * `App`
        * `NavBar`
        * `Routes`
        * `Footer`

The following routes are defined in the `Routes` component:
* `/`
    * `Home`
    * `RentalIndex`
        * `RentalIndexItem`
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
* `/rentals/search`
    * `FilterMenu`
    * `RentalIndex`
        * `RentalIndexItem`
    * `Map`
* `/rentals/:rentalId`
    * `RentalDetails`
        * `CreateBookingForm`
        * `Map`
        * `ReviewIndex`
            * `ReviewIndexItem`




