```javascript
{
    entities: {
        users: {
            // Users can see other guests reviews if it's on the location they are looking to book.
            12: {
                id: 12,
                email: "BunandBabe@forestpeeps.com",
                username: "Paul Bunyan",
                reservations: [2]
                reviews: [3],
                // picture: "natureenthusiats/paulandox.png",
            }
            18: {
                id: 18,
                email: "dangerman9000@gmail.com",
                username: "Johnny Action",
                reservations: [8]
                reviews: [6],
                // picture: "johnny.png",
            }
            5: {
                id: 5,
                email: "chihuahuamama@aol.com",
                username: "Karen Smith",
                reservations: [6]
                reviews: [13],
                // picture: "karen.png",
            }
        },
        spots: {
            24: {
                id: 24,
                user_id: 6,
                title: "Yosemite Campgrounds",
                campsite_description: "Camp at the base of Yosemite for easy access to spectacular views",
                longitude: 37.865101,
                latitude: -119.538329,
                guests_allowed: true,
                terrain: ["forest", "hot spring", "lake"],
                terrain: ["biking", "hiking", "fishing"],
                amenities: ["campfire", "picnic table", "potable water"],
            }
        },
        reservations: {
            2: {
                id: 2,
                user_id: 12,
                spot_id: 24,
                reservation_start: 11/12/21,
                reservation_start: 11/15/21,
            }
        },
        reviews: {
            3: {
                id: 3,
                userId: 12,
                spotId: 24,
                body: "This place offer amazing views and had no bugs!",
                recommended: true
            },
            6: {
                id: 6,
                userId: 18,
                spotId: 31,
                body: "Pretty nice. Good place to try some magic mushrooms. Got bit by a rattlesnake but I bit it back so it worked out.",
                recommended: true
            },
            13: {
                id: 3,
                userId: 5,
                spotId: 2,
                body: "The park ranger told me I couldn't use the spot just because I invited my friends to party with me. It wasn't even late. Like 3AM and the music wasn't that loud. Worst of all, they took away the fireworks I had planned for the baby reveal. Wouldn't recommended this place. I thought this was America.",
                recommended: false
            }
        },
    },
    ui: {
        loading: false,
        modal: "signup"
    },
    session: {
        currentUserId: 12
    },
    errors: {
        login: ["We can't seem to find you! Please retry your credentials."]
    }
}
```