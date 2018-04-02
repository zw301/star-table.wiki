Sample State


{
  entities: {
    restaurants: {
      1: {
        name: 'Masa',
        address: '10 Columbus Cir',
        
        phone_number: '415-986-2884',
        cuisine_type: 'deli',
        website: 'order.subway.com',
        description: 'Casual counter-serve chain for build-your-own sandwiches & salads.',
        opening: 09:00:00,
        closing: 21:00:00,
        favorites: 4,
        reservations: [3,5,6]
      }
      // ...more restaurants
    }
    reservations: {
      2: {
        customer_id: 57,
        restaurant_id: 1,
        number_of_people: 2,
        reservation_time: 19:00:00,
        reservation_date: 2017-11-25,
      }
      // ...more reservations
    }
    reviews: {
      40: {
        author_id: 57,
        restaurant_id: 26,
        stars: 5,
        comment: "One of the best in SF!!"
      }
      // ...more reviews
    }
  },
  
  ui: {
    loading: true/false
  },
  
  errors: {
    login: ["Incorrect username/password combination"],
    reservationsForm: ["Invalid reservation"],
  },
  
  session: {
    id: 1,
    first_name: "Jiro",
    last_name: "Ono",
    email: "thesushigod@opentable.com"
  }
}