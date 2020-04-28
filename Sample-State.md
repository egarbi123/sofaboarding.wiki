{
    entities: {
        users: {
            3: {
                id: 3,
                username: travelLover14,
                hosting_ids: [3, 6, 7],
                bookings_ids: []
            },
            6: {
                id: 6,
                username: localhost,
                hosting_ids: [5],
                bookings_ids: [1, 6]
            }
        },
        locations: {
            5: {
                id: 5,
                type: residence,
                photos: [www.url.com / location1, www.url.com / location5],
                calendar: {
                    April 5: 6,
                    April 6: 6
                }
            },
            7: {
                id: 7,
                type: park,
                photos: [www.url.com / location24, www.url.com / location52],
                calendar: { June 5: 12, July 4: 88 }
            }
        },
        reviews: {
            12: {
                reviewer_id: 5,
                reviewee_id: 32,
                info: "great host"
            },
            35: {
                reviewer_id: 93,
                reviewee_id: 12,
                info: "The park was a great place to gather."
            }
        },
        bookings: {
            22: {
                location_id: 75,
                guest_id: 12,
                info: January 12
            },
            15: {
                location_id: 5,
                guest_id: 98,
                info: March 2
            }
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        booking: ["Date cannot be blank"]
    },
    session: { currentUserId: 8 }
}`fdasdfa`