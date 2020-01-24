{
  entities: {
    users: {
        1: {
            id: 1,
            avatarId: 4
            username: "sav",
            gender: "Female",
            first_name: "Savannah",
            last_name: "Musladin",
            birthday: 29 Aug 1996,
            bio: "",
            city: "Lincoln",
            state: "California",
            country: "United States",
            website: "",
            twitter: "",
            facebook: "",
            instagram: "",
            followers: [5, 8, 4, 6, 3],
            following: [4, 3, 6, 2]
        }
    },
    photos: {
        1: {
            id: 1,
            userId: 5,
            title: "Photo",
            description: "This is a photo.",
            location: "",
            date: 1 Jan 2020,
            likes: [1, 7, 5, 2]
        }
    },
    comments: {
        1: {
            id: 1,
            authorId: 7,
            photoId: 3,
            content: "Nice!",
        }
    }
  },
  errors: {
    session: [],
  },
  session: { 
    currentUserId: 25
  }
}