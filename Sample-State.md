```js {
  entities: {
    sneakers: {
      1: {
        id: 1,
        name: "Air Jordan 1 Retro High OG 'Obsidian'",
        description: "Description text here",
        sku: "555088 140",
        release_date: "2019-08-31",
        colorway: "Sail/Obsidian-University Blue",
        brand: "Air Jordan",
        silhouette: "Air Jordan 1",
        technology: "Air",
        designer: "Peter Moore"
      },
      2: {
        id: 1,
        name: "Air Jordan 1 Retro High OG 'Banned' 2016",
        description: "Description text here",
        sku: "555088 001",
        release_date: "2016-09-03",
        colorway: "Black/Varsity Red-White",
        brand: "Air Jordan",
        silhouette: "Air Jordan 1",
        technology: "Air",
        designer: "Peter Moore"
      },
    },
    listings: {
      72: {
        id: 72,
        sneaker_id: 1,
        size: 10.5,
        price: 250,
        condition: "New"     
      },
    listings: {
      31: {
        id: 31,
        sneaker_id: 2,
        size: 9.0,
        price: 740,
        condition: "New"     
      },
    users: {
      11: {
        id: 11,
        email: "dunksnotdead@goat.com"        
      },
      25: {
        id: 25,
        email: "mj@goat.com"
      },
      37: {
        id: 37,
        email: "mambamentality@goat.com"
      }
    },
    shoppingCart: {
      27: {
        userID: 25,
        listingID: 42,
      },
      28: {
        userID: 25,
        listingID: 31,
      },
      29: {
        userID: 11,
        listingID: 74,
      }
      30: {
        userID: 11,
        listingID: 31,
      }
      31: {
        userID: 11,
        listingID: 83,
      }
    }
  },
  session: { currentUserId: 25 },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  }
}