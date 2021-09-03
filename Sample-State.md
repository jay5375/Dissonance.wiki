```js
{
    entities: {
        users: {
            1: {
                id: 1, 
                email: 'demouser@dissonance.com',
                username: 'demo_user'
            },
            2: {
                id: 2,
                email: 'test@dissonance.com',
                username: 'test'
            },
            3: {
                id: 3,
                email: 'Jonw@dissonance.com',
                username: 'JonW'
            }
        },
        servers: {
            1: {
                id: 1, 
                title: 'General',
                description: 'General server',
                ownerId: 2
            },
            2: {
                id: 2, 
                title: 'test',
                description: 'testing server',
                ownerId: 1
            },
            3: {
                id: 3, 
                title: 'Random',
                description: 'Random server',
                ownerId: 3
            }
        },

        userServers: {
            1: {
                id: 1,
                userId: 1,
                serverId: 1
             },
            2: {
                id: 2,
                userId: 3,
                serverId: 1
             },
            3: {
                id: 3,
                userId: 1,
                serverId: 2
             },

        channels: {
            1: {
                id: 1, 
                title: 'General',
                serverId: 1
            },
            2: {
                id: 2, 
                title: 'Testing',
                serverId: 3
            },
            3: {
                id: 3, 
                title: 'Random',
                serverId: 2
            }
        },
        messages: {
            1: {
                id: 1,
                body: 'asd',
                authorId: 1,
                channelId: 1,
                serverId: 2,
                createdAt: ''
            },
            2: {
                id: 2,
                body: 'asdf',
                authorId: 2,
                channelId: 1,
                serverId: 2,
                createdAt: ''
            },
            3: {
                id: 3,
                body: 'asdg',
                authorId: 3,
                channelId: 1,
                serverId: 2,
                createdAt: ''
            }
        },
        session: {
                currentUserId: 1
        },
        ui: {
           loading: false, 
            modal: 'Sign Up',
            modal: 'Sign In'
        },
        errors: {
            signIn: ['Invalid Email', 'Invalid Password'],
            signUp: ['Username taken', 'Invalid Username', 'Invalid Password']
        }
    }
}
```