# Sample State

```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'test',
                email: 'test@gmail.com'
            }
            ...
        },
        songs: {
            1: {
                id: 1,
                title: 'My First Song',
                artist: 'Michael Jackson',
                userId: 1,
                genre: 'Pop'
            }
            ...
        },
        listens: {
            1: {
                id: 1,
                songId: 1,
                userId: 4
            }
            ...
        },
        comments: {
            1: {
                id: 1,
                body: "This song is rocking",
                userId: 2,
                songId: 1
            }
            ...
        },
    },
    ui: {
        loading: true/false,
        modal: null/'login'/'signup'
    },
    errors: {
        login: ["incorrect credentials"],
        songUpload: ["file is incorrect format"],
        commentForm: ["comment cannot be blank"]
    },
    session: {
        currentUserId: 1
    }
}
```