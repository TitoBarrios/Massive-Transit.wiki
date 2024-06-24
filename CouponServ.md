This class is used to manage everything about the coupons.

## Constructor
This class is being used on a static way, so it uses the default constructor.

## Methods
### + static void editObjects
Sets the new vehicles where the coupon is applicable.
- Parameters
  - **Coupon** coupon: The coupon to be edited.
  - **Vehicle[]** vehicles: The applicable vehicles.

### + static void editObjects
Sets the new route sequences where the coupon is applicable.
- Parameters
  - **Coupon** coupon: The coupon to be edited.
  - **RouteSequence[]** routeSeqs: The applicable route sequences.

### + static void editObjects
Sets the new routes where the coupon is applicable.
- Parameters
  - **Coupon** coupon: The coupon to be edited.
  - **Route[]** routes: The applicable routes.

### + static void deleteObjects
Deletes every applicable object from the lists of a coupon.
- Parameters
  - **Coupon** coupon: The coupon to be editted.

### + static void deleteCouponFromObjects
Deletes a coupon from the list "coupons" of every applicable object.
- Parameters
  - **Coupon** coupon: The coupon to be deleted.

### + static Coupon[] filterAvailable
Returns the applicable coupons from the selected objects.
- Parameters
  - **Vehicle** vehicle: The vehicle to check its coupons.
  - **RouteSequence** routeSeq: The route sequence to check its coupons.
  - **Route[]** routes: The routes to check its coupons.
- Returns: The filtered coupons.

### + static Coupon[] filterAvailable
Returns the available coupons from a list.
- Parameters
  - **Coupon[]** coupons: The list to be filtered.
- Returns: The filtered coupons.

### + static Coupon[] filterPublic
Returns the public coupons from a list.
- Parameters
  - **Coupon[]** coupons: The list to be filtered.
- Returns: The filtered coupons.

### + static Coupon findBestCoupon
Returns the coupon with the best discount for a selected price.
- Parameters
  - **Coupon[]** coupons: The list to be filtered.
  - **int** price: The price to filter the coupons.
- Returns: The coupon with the best discount.

### + static boolean isRedeemWordAvailable
Returns if a selected redeem word is not being used by another coupon.
- Parameters
  - **String** redeemWord: The word to be compared.
- Returns: Is the redeem word available.

### + static Coupon searchCouponByWord
Returns the coupon with the selected redeem word.
- Parameters
  - **Coupon[]** coupons: The list of coupons to search.
  - **String** redeemWord: The word to be compared.
- Returns: The coupon with the redeem word selected.

### + static int discountedPrice
Returns the price applying the coupon's discount.
- Parameters
  - **Coupon** coupon: The coupon to be checked.
  - **int** price: The price to apply the discount.
- Returns: The discounted price.