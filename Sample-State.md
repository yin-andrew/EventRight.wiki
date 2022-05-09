```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                fname: "Andrew",
                lname: "test",
                email: "andrewtest@gmail.com"
            },
            2: {
                id: 2,
                fname: "John",
                lname: "Smith",
                email: "johnsmith@gmail.com"
            },
            3: {
                id: 3,
                fname: "Jane",
                lname: "Smith",
                email: "janesmith@gmail.com"
            },
        },
        events: {
            1: {
                id: 1,
                creator_id: 1,
                title: "Self-defense Class for Beginners",
                description: "learn basic self-defense moves",
                category_id: 1,
                start_date: 2020-11-04,
                start_time: 16:00:00,
                end_time: 18:00:00,
            },
            2: {
                id: 2,
                creator_id: 3,
                title: "South Asian Fusion Food Festival",
                description: "Variety of food trucks and vendors with a fusion twist",
                category_id: 2,
                start_date: 2020-09-04,
                start_time: 10:30:00,
                end_time: 14:30:00,
            },
            3: {
                id: 3,
                creator_id: 2,
                title: "Bluegrass at the Shack",
                description: "father-son duo hank williams and hank williams jr. descend upon the Shack for the evening",
                category_id: 3,
                start_date: 2020-12-14,
                start_time: 19:00:00,
                end_time: 23:0:00,
            },
        },
        registrations: {
            1: {
                id: 1,
                user_id: 2,
                event_id: 3
            },
            2: {
                id: 2,
                user_id: 3,
                event_id: 1
            },
            3: {
                id: 3,
                user_id: 1,
                event_id: 2
            }

        },
        bookmarks: {
            1: {
                id: 1,
                user_id: 1,
                event_id: 2
            },
            2: {
                id: 2,
                user_id: 2,
                event_id: 3
            },
            3: {
                id: 3,
                user_id: 3,
                event_id: 1
            }
        },
        categories: {
            1: {
                id: 1, 
                category: "educational"
            },
            2: {
                id: 2,
                category: "food"
            },
            3: {
                id: 3,
                category: "music"
            }
        }
    },
    ui: {
        loading: true/false,
        modals: "tickets",
    },
    errors: {
        session: ["Incorrect username/password"], ["Please enter a valid email"], ["Password must be a minimum of 6 characters"] 
        eventForm: ["Title cannot be blank"], ["Description cannot be empty"]
    },
    session: { currentUserId: 1 }
}