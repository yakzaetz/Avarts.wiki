Frontend Routes
- Root
    - App
        - `Navbar` 
            - `NavLinks`
        - [ Main Component ]
        - `Footer`

## If not logged in:

- `/` 
    - `SplashContent`
        - `Login Header`
        - `Signup button`
- `/login`
    - `Login Header`
    - `LoginForm`


- `/signup`
    - `LoginHeader`
    - `SignupForm`

## When logged in:

- `/feed` - activities feed, homepage
    - `Userinfo`
    - `UserStats`
    - `Activities`
        - `ActivityIndex`
             - `ActivityIndexItem`


- `/users/:userId` - user profile
    - `UserProfile`
        - `UserActivities`
             - `UserActivityIndexItem`
         
    - `UserStats`


- `/activities/new` - create an activity
    - `CreateActivityForm`

- `/activities/:activityId` - activity show
    - `ActivityItem`

- `/activities/:activityId/edit` - update an activity
    - `EditActivityForm`


- `/routes` - routes feed, homepage
    - `RouteItem`

- `/routes/new` - create a route
    - `CreateRoute`

- `/routes/:routeId` - route show
    - `RouteItem`

- `/routes/:routeId/edit` - update a route
    - `EditRoute`