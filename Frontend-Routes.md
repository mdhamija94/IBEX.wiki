## Frontend Routes

My components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component will be rendered here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `login`
  * `LoginForm`
* `signup`
  * `SignupForm`
* `/sneakers/:sneakerId`
  * `ProductComponent`
  * `ListingIndex`
    * `ListingIndexItem`
* `/sneakers/:sneakerId/listing/:listingId`
  * `ListingComponent`
    * `ListingIndexItem`
* `/cart`
  * `CartComponent`
  * `ListingIndexItem`s