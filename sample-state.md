# sample state

    `entities` : {
       
          movies: {
            1: {
                id: 1,
                genres: [array  of genre ids]
                rating: displays user rating or avg rating
                description: "a description of the movie"
                title: "TITLE"
            }
        }
         genres: {
            1: {
                horror: {
                    id : the genre id i.e. "1"
                    // description
                    // list of movie ids
                }
            }
            2: {
                fantasy: {
                    id: "2"
                    // etc
                }
            }
        }

        my_list: {
            movies: [queue of movie ids]
        }

        likes: {
            // have a user id
            // and a movie id
            // only one like per movie 
        }

        session: {
            // current_user
        }
    }
