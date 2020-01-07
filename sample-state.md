```
{
  entities:{
     user:{
          id:1,
          username:"smith123",
          email:"smith123@abc.com",
          icon_url: ""
     },
     questions:{
          3:{
             id:3 ,
             authorId:1,
             title:"What is a food that starts with J",
          },
          4:{
             id: 4,
             authorId: 1,
             title:"Do you feed your cat or dog when you eat?",
          }
     }
     answers:{
          50:{
             id:50,
             authorId:2,
             authorName: "john456",
             questionId: 3,
             body: "Jambalaya: Meat and vegetables mixed with rice. From Louisiana."
          },
          6:{
             id:6,
             authorId:10,
             authorName: "mary789",
             questionId: 3,
             body: "There are many foods are available start with letter j. some delecious and tasty foods are listed below: 1.junck food. junk food is the very tasty and fast food.But it contains many side effects",
          }
     }
     comments:{
           7:{
              id:7,
              authorId:1,
              answerId: 50,
              body:"Good answer! Thanks!"
           },
           8:{
              id:8,
              authorId:2,
              answerId: 6,
              body:"Please explain more."
           }
     }
   }
   errors: {
      login: ["Invalid credentials"],
      bookings: ["Check out date cannot be earlier than check in date"]
  }
  session:{
       currentUserId: 1 
  }
}
```