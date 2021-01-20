
```js
{
    entities: {
        users:{
            1:{
                id: 1,
                email: 'Frank@gmail.com',
               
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
            }
        },
        routes: {
            1: {
                id: 1,
                userId: 1,
                title: 'park run',
                startPointLat: 40.630817,//coordinates
                startPointLong:74.1076513,//coordinates
                endPointLat: 40.626070, //coordinates
                endPointLong: 74.133939,//coordinates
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
            5:{
                id: 5,
                userId: 1,
                comment:'NICE RUN!!!',
                date: 1/22/20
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
    ui: {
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