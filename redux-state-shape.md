```js
store = {  

  reviews: {

    review: {
        id: number,
        review: string,
        stars: number,
      },

    reviews: {
        id: number,
        spotId: number,
        userId: number,
        review: string,
        stars: number,
        updatedAt: string,
        createdAt: string,
        User: {
          id: number,
          firstName: string,
          lastName: string,
        },
        ReviewImages: []
      }[],
  },

  session: {
    user: {
      id: number,
      email: string,
      firstName: string,
      lastName: string,
      username: string,
    }
  },  

  spots: {
    allSpots: {
        id: number,
        ownerId: number,
        address: string,
        addressNumber: string | null,
        avgRating: number,
        city: string,
        country: string,
        description: string,
        name: string,
        place: string,
        type: string,
        price: number,
        zipcode: string,
        createdAt: string,
        updatedAt: string,
        lat: number | null,
        lng: number | null,
        previewImages: string[]
      }[],

    singleSpot: {
      id: number,
      address: string,
      addressNumber: string | null,
      avgRating: number,
      city: string,
      country: string,
      description: string,
      name: string,
      place: string,
      type: string,
      price: number,
      zipcode: string,
      createdAt: string,
      updatedAt: string,
      lat: number | null,
      lng: number | null,
      Owner: {
        id: number,
        firstName: string,
        lastName: string,
      },
      SpotImages: {
        id: number,
        url: string,
        preview: boolean,
      }[],
    },
  },
};```