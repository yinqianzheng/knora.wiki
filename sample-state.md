```
{
  session:{
       currentUser: {
          id:1,
          username:"smith123",
          email:"smith123@abc.com",
          iconUrl: "",
          numOfFollowers: 2,
          numOfFollowings: 3
       }
  }
  entities:{
     questions:{
        3:{
           id:3 ,
           authorId:1,
           title:"What is a food that starts with J",
           numOfFollows: 5,
           bestAnswer: {
              id: 2,
              question_id: 4,
              author: {
                 id: 5,
                 image_url: "http//...",
                 name: "yin",
              },
              body: "haha"
           },
           views: 12,
           upvote: 9
        }   
     }
     answer:{
        3:{
           id:3 ,
           title:"What is a food that starts with J",
           numOfFollows: 5,
           numOfAnswers: 6,
           topics: [a, b, c]
        },
        50:{
           id:50,
           title:"What is a food that starts with C",
           numOfFollows: 5,
           numOfAnswers: 6,
           topics: [a, b, c]
        }   
     },
     profile:{
        user:{
           id:1,
           username:"smith123",
           email:"smith123@abc.com",
           iconUrl: "",
           numOfFollowers: 2,
           numOfFollowings: 3,
           numOfQuestions: 2,
           numOfAnswers: 3
        },
        questions:{
           3:{
              id:3 ,
              title:"What is a food that starts with J",
              numOfFollows: 5,
              numOfAnswers: 6
           },
        },
        answers:{
           80:{
              id:80 ,
              question:"Can a dog eat shrimp?",
              body: "yes",
              numOfViews: 5,
              numOfUpvote: 6
           },
        },
     }
   }
   errors: {
      session: ["Invalid password!"]
   }
}
```