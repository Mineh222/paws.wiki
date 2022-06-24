```JavaScript
store = {
    session: {},
    doggyDayCareDetail: {
        doggyDayCareId: {
                doggyDayCareData,
                user: {userData for doggyDayCare owner},
                reviews: {
                    reviewId: {
                            reviewData,
                            user: {userData of author}
                    },
                    optionalOrderedList: []
                }
        }
    },
    allDoggyDayCares: {
        doggyDayCareId: {
            doggyDayCareData,
            user: {userData for doggyDayCare owner}
        },
        optionalOrderedList: []
    }
}
```