```
{
    entities: {
        movies: {
            1: {
                id: 1,
                title: "Chilling Adventures of Sabrina",
                genre: ["Scary", "Dark", "Fantasy", "Horror"],
                description: "Magic and mischief collide.",
                match_percent: 1.0
            },
            2: {
                id: 2,
                title: "The Queen's Gambit",
                genre: ["TV Shows Based on Books", "Social Issue", "Dramas"],
                description: "From humble beginnings to taking the chess world by storm.",
                match_percent: 1.0
            },
            3: {
                id: 3, 
                title: "Sense 8",
                genre: ["Sci-Fi", "Thriller", "Dramas"],
                description: "A new type of human experience evolves. Are we ready?",
                match_percent: 1.0
            }
        },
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
            }
        },
        errors : {
            login: ["Sorry, this email's already associated with another account"],
        }
    }
}

```