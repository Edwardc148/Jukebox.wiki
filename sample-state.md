## Sample State

{
  users: {
    {
      id: 1,
      email: "edward@gmail.com",
      img_url : "something.com",
      about: "some text"
      stations: [1, 2]
    }
  }
  stations: {
    1: {
      name: 'Initial Song Station',
      songsId: [4]
    },
    2: {
      name: 'Another Song Station',
      songIds: [7, 8, 9]
    }
  }
  songs: {
    4: {
      name: "name of song",
      artist: 8,
      album: 114,
      duration: "3:30"
    }
  }
  albums: {
    114: {
      name: "name of album",
      artist: 8
    }
  }
  artist: {
    8: {
      name: "name of artist"
    }
  }
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Username already taken or password too short"]
  }
  session: {
    id: 1,
    email: "edward@gmail.com"
  }
}