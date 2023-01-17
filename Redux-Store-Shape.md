# Redux Store Shape
```  
  session: { user: {} }
  business: {
    // Notice there are two slices of state within business. This is to handle your two different routes for getting a business.
    allBusinesses: {
      [businessId]: {
        businessData,
      },
      // These optional ordered lists are for you to be able to store an order in which you want your data displayed.
      // you can do this on the frontend instead of in your slice is state which is why it is optional.
      optionalOrderedList: [],
    },
    userBusinesses: {
      [businessId]: {
        businessData
      }
    }
    // Notice singleBusiness has more data that the allBusinesses slice.
    singleBusiness: {
      businessData,
      BusinessImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },
  // Again the idea here is two have separate slices for the different data responses you receive from your routes.
  // For example, you could use each of these slices specifically for the component you are dealing with on the frontend.
  reviews: {
    // When on a single business, use the business slice.
    allReviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Business: {
          businessData,
        },
        ReviewImages: [imagesData]
      }
    }
    businessReviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
    // When on the user's reviews, use the user slice.
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Business: {
          businessData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
  }
```