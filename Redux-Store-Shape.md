```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            images: {normalizedImageData}
        },
        orderedSpotsList: [],
        selectedSpot: {
         spotId: {
            spotData,
            images: {normalizedImageData}
        }
      },
    },
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        orderedBookingList: []
    }
}
```