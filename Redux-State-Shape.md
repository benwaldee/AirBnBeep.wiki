`store = {
    session: {
        user: {
            id,
            firstName,
            lastName,
            email,
            username,
            token,
        }
    },
    spots: {
        allSpots: {
            id: {
                id,
                address,
                city,
                ownerId,
                state,
                country,
                lat,
                lng,
                name,
                description,
                price,
                createdAt,
                updatedAt,
                avgRating,
                previewImage,
            },
        },
        oneSpot: {
            id,
            ownerId,
            address,
            city,
            state,
            country,
            lat,
            lng,
            name,
            description,
            price,
            createdAt,
            updatedAt,
            numReviews,
            avgStarRating,
            Images: [
                {
                    id,
                    imageableId,
                    url,
                }
            ],
            Owner: {
                id,
                firstName,
                lastName,
            }
        }
    },
    reviews: {
        oneSpotReviews: {
            id: {
                id,
                userId,
                spotId,
                review,
                stars,
                createdAt,
                updatedAt,
                User: {
                    id,
                    firstName,
                    lastName,
                },
                Images: []
            }
        }
    }
}
`