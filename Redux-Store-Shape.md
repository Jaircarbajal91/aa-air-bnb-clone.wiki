```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            images: {normalizedImageData}
        },
        orderedSpotsList: []
    }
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