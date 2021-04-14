```
{
    entities: {
        videos: {
            1: {
                id: 1,
                title: "Chilling Adventures of Sabrina",
                genreIds: [1, 2, 3],
                description: "Magic and mischief collide.",
                video: AWS blob here,
                thumbnail: AWS blob here
            },
            2: {
                id: 2,
                title: "The Queen's Gambit",
                genre: [1, 2],
                description: "From humble beginnings to taking the chess world by storm.",
                video: AWS blob here,
                thumbnail: AWS blob here
            },
            3: {
                id: 3, 
                title: "Sense 8",
                genre: [1, 2, 3],
                description: "A new type of human experience evolves. Are we ready?",
                video: AWS blob here,
                thumbnail: AWS blob here
            }
        },
        lists : {
            1: {
                videoId: 3
            }
        },
        genres : {
            1: {
                id: 1,
                genre: "Trending",
                videoIds: [1, 2, 3]
            }
            2: {
                id: 2, 
                genre: "Drama",

            }
            3: {
                id: 3,
                genre: "Sci-Fi/Fantasy"
            }
        },
        Users: {
            1: {
                id: 1,
                email: movie_lover333@gmail.com
            }
        },

    session : {
            id: 1
    },
    errors : {
            login: ["Sorry, this email's already associated with another account"],
    }
}
```