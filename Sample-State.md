# Sample State
```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Usain Bolt",
                email: "irunfast@goldmedal.com"
            },
            2: {
                id: 2,
                username: "Michael Phelps",
                email: "iluvweed@swimslikedolphin.com"
            }
        },
        routes: {
            1: {
                id: 1,
                name: "Morning Jog",
                description: "Very easy",
                distance: 100.00,
                user_id: 1
            }
        },
        workouts: {
            1: {
                id: 1,
                sport: "Running",
                title: "September 7 Jog",
                description: "finished it 10 minutes faster",
                distance: 120.00,
                date: 09-07-00,
                duration: 00:56,
                user_id: 2,
                route_id: 1
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        signUp: ["Invalid username or password"],
        signIn: ["Incorrect username or password"],
        workoutFormError: ["Workout name and date cannot be blank"],
        routeFormError: ["Route name cannot be blank"]
    },
    session: { currentUserId: 12 }
}
```