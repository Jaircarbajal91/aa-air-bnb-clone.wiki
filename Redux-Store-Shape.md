```js
store = {
    session: {
         user: {
            id,
            firstName,
            lastName,
            username,
            email,
         },
    },
    spots: {
        spotId: {
            id,
            city,
            country,
            createdAt,
            description,
            lat,
            lng,
            name,
            ownerId,
            previewImage,
            price,
            state,
            updatedAt,
            images: {normalizedImageData}
        },
        orderedSpotsList: [{spot1}, {spot2}, {spot3}],
        selectedSpot: {
          spotId: {
             id,
             city,
             country,
             createdAt,
             description,
             lat,
             lng,
             name,
             ownerId,
             previewImage,
             price,
             state,
             updatedAt,
        }
      },
    },
    bookings: {
        bookingId: {
            id,
            endDate,
            startDate,
            spotId,
            createdAt,
            updatedAt,
            Spot: {
                id,
                city,
                country,
                createdAt,
                description,
                lat,
                lng,
                name,
                ownerId,
                previewImage,
                price,
                state,
                updatedAt,
            }
        },
        orderedBookingList: [{booking1}, {booking2}, {booking3}]
    }
}
```