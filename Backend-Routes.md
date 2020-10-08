# Backend Routes

## HTML:
* ```GET``` / StaticPagesController#root

## API Endpoints:

### ```users```
* ```GET``` /api/users - user info to display feed, workouts, routes
* ```POST``` /api/users - signup

### ```session```
* ```POST``` /api/session - login
* ```DELETE``` /api/session - logout

### ```routes```
* ```GET``` /api/routes - gets all routes
* ```GET``` /api/routes/:id - gets a route
* ```GET``` /api/users/:user_id/routes - returns all user's routes
* ```POST``` /api/routes - creates a route
* ```PATCH``` /api/routes/:id - edits a route
* ```DELETE``` /api/routes/:id - deletes a route

### ```workouts```
* ```GET``` /api/users/:user_id/workouts - gets all workouts by user
* ```GET``` /api/workouts - gets all workouts
* ```GET``` /api/workouts/:id - gets a workout
* ```POST``` /api/workouts - creates a workout
* ```PATCH``` /api/workouts/:id - edits a workout
* ```DELETE``` /api/workouts/:id - deletes a workout