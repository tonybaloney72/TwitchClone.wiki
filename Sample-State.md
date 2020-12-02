```json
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