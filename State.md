
```js
{
    entities: {
        users:{
            1:{
                id: 1,
                userName: 'Frank',
                imgUrl: null //optional profile image
            }
        },
        workouts: {
            1: {
                id: 1,
                title: 'morning run',
                description: 'Was a tough one today',
                time: "11:33am EST ",
                day: "01/11/20",
                type: "long run",
                routeId: 1,
                completed: "yes",
                imgUrl: null //optional images can be uploaded 
            }
        },
        routes: {
            1: {
                id: 1,
                userId: 1,
                title: 'park run',
                startPoint: [40.630817, 74.1076513],//coordinates
                endPoint: [40.626070, 74.133939],//coordinates
                imgUrl: 'https://www.google.com/maps'  //GPS image of the route included

             },
            2: {
                id: 2,
                userId: 1,
                title: 'neighborhood run',
                startPoint: [41.340817, 72.10344513],//coordinates
                endPoint: [43.4355070, 73.1455939],//coordinates
            }
         },
        comments: {
            1:{
                id: 1,
                userId: 2,
                comment:'NICE RUN!!!',
                workOutID:3
           }
        },
        friends:{
            1:{
                id:1,
                userId:1,
                friendId: 2,
            }
        }
    },
    ul: {
        modal: true/false
    },
    errors:{
        login:["Incorrect username/password", "Username already exist"],
        routeForm:['Route needs a title', 'Route Needs a Starting Point', 'Route Needs a End Point'],
        workOutForm:['Workout needs a title', "Workout Needs a Route"]


    },
    session:{ currentuserId: 43}
}
```