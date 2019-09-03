```{
  entities: {
    sneakers: {
      1: {
        id: 1,
        name: "Air Jordan 1 Retro High OG 'Obsidian'",
        description: "Description text here",
        sku: 555088 140,
        img_url: "http://aws.img.url.secure.link.com",
        release_date: "2019-08-31",
        colorway: "SAIL/OBSIDIAN-UNIVERSITY BLUE",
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
    users: {
      11: {
        id: 11,
        username: "sneakerboi420",
        cartedSneakerIds: [1, 3, 12, 42],        
      },
      25: {
        id: 25,
        username: "dunksnotdead",
        cartedSneakerIds: [2, 7, 16],
      }
    },
    shoppingCartItems: {
      42: {
        userID: 25,
        listingID: 472,
      },
      43: {
        userID: 14,
        listingID: 557,
      },
      44: {
        userID: 19,
        listingID: 321,
      }
    },
    shoppingCart: {
      10: {
        userID: 25,
        shoppingCartItems: [42, 76, 91],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}