```
{
    entities: {
        movies: {
            1: {
                id: 1,
                title: "Chilling Adventures of Sabrina",
                genre: [1, 3, 2],
                description: "Magic and mischief collide.",
                match_percent: 1.0
            },
            2: {
                id: 2,
                title: "The Queen's Gambit",
                genre: [3, 4, 6],
                description: "From humble beginnings to taking the chess world by storm.",
                match_percent: 1.0
            },
            3: {
                id: 3, 
                title: "Sense 8",
                genre: [3, 4, 1],
                description: "A new type of human experience evolves. Are we ready?",
                match_percent: 1.0
            }
        },
        genres : {
            1: {
                id: 1,
                genre: "Spooky"
            }
            2: {
                id: 2, 
                genre: "Dark"
            }
            3: {
                id: 3,
                genre: "Sci-Fi"
            }
            4: {
                id: 4, 
                genre: "Drama"
            }
        }
        Users: {
            1: {
                id: 1,
                email: movie_lover333@gmail.com
            },
            2: {
                id: 2,
                email: bingwatching@juno.com
            },
            3: {
                id: 3,
                email: nytimescritic@nytimes.com
            },

        sessions : {
            session: { currentUserId: 2 }
        },
        errors : {
            login: ["Sorry, this email's already associated with another account"],
        }
    }
}
```