# Frontend Routes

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
  * `LoginFormComponent`
* `signup`
  * `SignupFormComponent`
* `/sneakers/:sneakerId`
  * `SneakerComponent`
  * `ListingIndexComponent`
    * `ListingIndexItemComponent`
* `/cart`
  * `CartComponent`
     * `CartIndexComponent`
     * `CartItemsComponent`
* `/styles`
  * `StyleComponent`