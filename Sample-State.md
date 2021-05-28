```javascript 
{
     entities: {
	 users: {
            1: {
                id: 1,
                fName: "Ron",
                lName: "Swanson",
                zipCode: 97070,
                reviewsIds: [1, 3]
            },
            2: {
                id: 2,
                fName: "Philbert",
                lName: "McNeckbeard",
                zipCode: 95014,
                reviewsIds: [2]
            }
         },
	 businesses: {
            21: {
                id: 21,
                name: "Glimpses of Wonder & Warfare",
                address: "16771 SW 12th St d",
                state: "OR",
                city: "Sherwood",
                zipCode: 97140,
                opening: 12,
                closing: 19,
                phoneNum: 5036101208,
                website: "www.glimpsesofwonder.com",
                priceRange: "$",
                reviewsIds: [1, 3],
                categories: [1, 2, 3]
            },
            47: {
                id: 47,
                name: "Versus Board Games",
                address: "12551 SW Main St",
                state: "OR",
                city: "Tigard",
                zipCode: 97223,
                opening: 12,
                closing: 18,
                phoneNum: 9713129566,
                website: "www.versusboardgames.com",
                priceRange: "$$",
                reviewsIds: [2],
                categories: [1, 2]
            }
         },
         reviews: {
            1: {
                id: 1,
                rating: 4.5,
                message: "Great selection of my favorite Warhammer models and Citadel paints!",
                user_id: 1,
                business_id: 47
            },
            2: {
                id: 2,
                rating: 3,
                message: "Decent prices, and had an event that got me 5% off which was nice. Clerk kind of reeked though",
                user_id: 2,
                business_id: 21
            },
            3: {
                id: 3,
                rating: 5,
                message: "Such a clean store, and the staff were all helpful. Bonus, they even wore deodorant (shocking in this industry)",
                user_id: 1,
                business_id: 47
            }
         },
         categories: {
            1: {
                id: 1,
                name: "Board Games"
            },
            2: {
                id: 2,
                name: "Miniatures"
            },
            3: {
                id: 3,
                name: "Hosts Game Events"
            }
         }
     },
     ui: {
	loading: true/false
     },
     errors: {
	login: ["Incorrect email and/or password"],
		review: ["Must fill in the rating", "Review field cannot be empty"]
     },
     session: {
	currentUser: 3
     }
}