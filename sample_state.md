``` js
{
  entities: {
    movies: {
        1: {
            id: 1,
            title: "Inception",
            description: "Dom Cobb (Leonardo DiCaprio) is a thief 
            with the rare ability to enter people's dreams and 
            steal their secrets from their subconscious. His skill 
            has made him a hot commodity in the world of corporate 
            espionage but has also cost him everything he loves. 
            Cobb gets a chance at redemption when he is offered a 
            seemingly impossible task: Plant an idea in someone's 
            mind. If he succeeds, it will be the perfect crime, 
            but a dangerous enemy anticipates Cobb's every move.",
            rating: "pg-13",
            director: "Christopher Nolan"
        },
        2: {
            id: 2,
            title: "Saving Private Ryan",
            description: "Captain John Miller (Tom Hanks) takes 
            his men behind enemy lines to find Private James Ryan, 
            whose three brothers have been killed in combat. 
            Surrounded by the brutal realties of war, while searching 
            for Ryan, each man embarks upon a personal journey and 
            discovers their own strength to triumph over an uncertain 
            future with honor, decency and courage.",
            rating: "r",
            director: "Steven Spielburg"
        },
        3: {
            id: 3,
            title: "The Emperor's New Groove",
            description: "Arrogant young Emperor Kuzco is transformed 
            into a llama by his power-hungry advisor -- the devious 
            diva Yzma. Stranded in the jungle, Kuzco's only chance to 
            get back home and reclaim the high life rests with a 
            good-hearted peasant named Pacha. Together, they must return 
            Kuzco to the throne before Yzma tracks them down and 
            finishes him off.",
            rating: "g",
            director: "Mark Dindal"
        }
    },
    myList: {
        1: {
            id: 1,
            userId: 3,
            movieId: 5
        },
        2: {
            id: 2,
            userId: 3,
            movieId: 12
        },
        3: {
            id: 3,
            userId: 3,
            movieId: 7
        }
    },
    genres: {
        1: {
            id: 1,
            genre: "Comedy",
            movieId: [3,6,56]
        },
        2: {
            id: 2,
            genre: "Drama",
            movieId: [2,3,20,42]
        },
        3: {
            id: 3,
            genre: "Suspense/Thriller",
            movieId: [1,4,9]
        }
    },
    movieGenres: {
        1: {
            id: 1,
            genreId: 5,
            movieId: 3
        },
        2: {
            id: 2,
            genreId: 5,
            movieId: 22
        },
        3: {
            id: 3,
            genreId: 7,
            movieId: 22
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    sessionErrors: ["Incorrect username or password"]
    serverErrors: ["Sorry, that content is unavailable right now"]
  },
  session: { id: 1, username: "demouser", email: "demouser@demouser.com" }
}
```