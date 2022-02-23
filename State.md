State

```
{
   entities {
     users: {
       1: {
           id: 1,
           email: "person1@gmail.com",
           name: "Person One",
           gender:
           birthday:
           location:
           weight:
       },
       2: {
           id: 1,
           email: "person1@gmail.com",
           name: "Person One",
           gender:
           birthday:
           location:
           weight:
       },
       3: {
           id: 1,
           email: "person1@gmail.com",
           name: "Person One",
           gender:
           birthday:
           location:
           weight:
       },
    },
     activities: {
       1: {
           id: 1,
           authorId: 1,
           activity_type:
           date:
           time:
           hours:
           minutes:
           seconds: 
           distance:
           title: 
           description:
       },
       2: {
           id: 2,
           authorId: 1,
           activity_type:
           date:
           time:
           hours:
           minutes:
           seconds: 
           distance:
           title: 
           description:
       },
       3: {
           id: 3,
           authorId: 1,
           activity_type:
           date:
           time:
           hours:
           minutes:
           seconds: 
           distance:
           title: 
           description:
       },
     },
     routes: {
        1: {
          distance:
          title:
          path:
          user_id:
        }
        2: {
          distance:
          title:
          path:
          user_id:
        }
        3: {
          distance:
          title:
          path:
          user_id:
        }
     }
   },
  ui: {
    loading: true/false,
    modalOpen: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["body cannot be blank"]
  },
  session: { currentUserId: 1 }
  
}