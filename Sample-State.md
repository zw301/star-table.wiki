Sample State
```JS
{
  entities: {
    users: {
      99: {
        username: 'psyduck',
        email: 'psyduck@pokemon.com',
        first_name: 'Psyaya',
        last_name: 'Duck',
        phone_number: ''
      }
    }
    restaurants: {
      1: {
        owner_id: 1,
        name: 'Masa',
        address: '10 Columbus Cir',
        star: 3,
        city: 'New York',
        zipcode: 10019
        phone: '212-823-9800',
        open_time: '12:00:00',
        close_time: '22:00:00',
        cuisine: 'Japanese',
        rating: 5,
        num_of_rating: 100,
        num_of_review: 100,
      }
      // ...more restaurants
    }
    photos: {
      2: {
        url: 'https://si.wsj.net/public/resources/images/BN-EF782_mag091_GR_20140822172842.jpg',
        restaurant_id: 1
      }
      // ...more photos
    }
    reservations: {
      10: {
        user_id: 12,
        restaurant_id: 1,
        time: '18:00:00',
        date: '02/01/2018'
        seats: 2,
      }
      // ...more reservations
    }
    favorites: {
      12: {
        user_id: 11,
        restaurant_id: 1,
      }
      // ...more favorites
    }
    reviews: {
      20: {
        user_id: 16,
        restaurant_id: 2,
        rating: 5,
        comment: 'OMG!'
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
```