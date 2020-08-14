# sample state

    entities: {
       
          videos: {
            1: {
                id: 1,
                genres: [array  of genre ids]
                rating: displays user rating or avg rating
                description: "a description of the video"
                title: "TITLE"
            }
        }
         genres: {
            1: {
                horror: {
                    id : the genre id i.e. "1"
                    // description
                    // list of video ids
                }
            }
            2: {
                fantasy: {
                    id: "2"
                    // etc
                }
            }
        }

        myList: {
            videos: [queue of video ids]
        }

        likes: {
            // have a user id
            // and a movie id
            // only one like per video 
        }

        session: {
            // current_user
        }
        errors: {
            errors: array of errors
        }
    }
