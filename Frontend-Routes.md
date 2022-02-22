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

- `/feed` - activities feed, homepage
    - `Userinfo`
    - `UserStats`
    - `Activities`
        - `ActivityIndex`
             - `ActivityIndexItem`


- `/users/:userId` - user profile
    - `UserProfile`
        - `UserActivities`
             - `UserActivityIndex`
                   - `UserActivityIndexItem`
         
    - `UserStats`


- `/activities/new` - create an activity
- `/activities/:activityId` - activity show
- `/activities/:activityId/edit` - update an activity
- `/routes` - routes feed, homepage
- `/routes/new` - create a route
- `/routes/:routeId` - route show
- `/routes/:routeId/edit` - update a route