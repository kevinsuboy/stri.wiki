# Frontend Routes

### Components:
* Root
  * App
    * Nav
    * ```main```
    * Footer

### Routes:
* ```/```
  * Splash
* ```/login```
  * SessionForm
* ```/signup```
  * NewUserForm
* ```/dashboard```
  * ActivitiesIndex
  * UserPreview

#### ```users```
* ```/users/:userId```
  * UserProfileComponent

#### ```routes```
* ```/routes```
  * RouteIndex
    * RouteIndexItem
* ```/routes/new```
  * NewRouteForm
* ```/routes/:routeId/edit```
  * EditRouteForm

#### ```activities```
* ```/activities```
  * ActivityIndex
    * ActivityIndexItem
* ```/activities/:activitiesId```
  * ActivityDetails
* ```/activities/new```
  * NewActivityForm
* ```/activities/:activityId/edit```
  * EditWorkoutForm

