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
        * `Bookings`
* `/rentals`
    * `FilterMenu`
    * `RentalIndex`
        * `RentalIndexItem`
* `/rentals/:rentalId`
    * `SingleRentalView`
        * `CreateBookingForm`
        * `ReviewIndex`
            * `ReviewIndexItem`
        * `CreateReviewForm`




