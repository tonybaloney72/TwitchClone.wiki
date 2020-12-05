```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'user1',
                email: 'user1@email.com'
            }
            2: {
                id: 1,
                username: 'user2',
                email: 'user2@email.com'
            }
        }
        channels: {
            1: {
                id: 1,
                userId : 1,
                followers: 1,
                streaming: true/false
            }
            2: {
                id: 2,
                userId : 2,
                followers: 1,
                streaming: true/false
            }
        }
        follows: {
            1: {
                channelId: 1,
                userId: 2,
            }
            2: {
                channelId: 2,
                userId: 1,
            }
        }
        clips: {
            1: {
                id: 1,
                channelId: 1,
                category: 'music'
                title: 'Shredding The Piano'
            }
            2: {
                id: 2,
                channelId: 2,
                category: 'some_video_game'
                title: 'crazy_moment'
            }
        }
        messages: {
            1: {
                id: 1,
                body: 'pog kappa twitch chat general stuff',
                userId: 2,
                clipId: 1
            }
            2: {
                id: 2,
                body: 'kekw',
                userId: 1,
                clipId: 1
            }
        }
    ui: {
        modal: true/false,
        darkMode: true/true
    }
    errors: {
        loginAttempt: ["Incorrect username/password combination"]
    }
    session: { currentUserId: 1 }
}
```