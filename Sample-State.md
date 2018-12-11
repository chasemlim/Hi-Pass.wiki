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
                user_id: 1,
                genre: 'Pop'
            }
            ...
        },
        listens: {
            1: {
                id: 1,
                song_id: 1,
                user_id: 4
            }
            ...
        },
        comments: {
            1: {
                id: 1,
                body: "This song is rocking",
                user_id: 2,
                song_id: 1
            }
            ...
        },
    },
    ui: {
        loading: true/false,
        // more??
    },
    errors: {
        login: ["incorrect credentials"],
        songUpload: ["file is incorrect format"],
        commentForm: ["comment cannot be blank"],
        // more??
    },
    session: {
        currentUserId: 1,
        // more??
    }
}
```