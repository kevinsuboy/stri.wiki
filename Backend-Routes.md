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

### ```activities```
* ```GET``` /api/users/:user_id/activities - gets all activities by user
* ```GET``` /api/activities - gets all activities
* ```GET``` /api/activities/:id - gets a activity
* ```POST``` /api/activities - creates a activity
* ```PATCH``` /api/activities/:id - edits a activity
* ```DELETE``` /api/activities/:id - deletes a activity