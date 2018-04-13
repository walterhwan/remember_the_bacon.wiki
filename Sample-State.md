
```js
{
  entities: {
    lists: {
      21: {
        id: 21,
        name: 'shopping list',
        taskIds: [1, 2]
      }
    },
    tasks: {
      1: {
        id: 1,
        listId: 21,
        description: 'buy some bacon',
        dueDate: '28 Feb 2019',
        estimate: '30',
        completed: false
      },
      2: {
        id: 2,
        listId: 21,
        description: 'buy some cookies',
        dueDate: '20 Feb 2019',
        completed: true
      }
    }
  },
  ui: {
    completed: false
  },
  errors: {
    session: ["Incorrect username or password"],
  },
  session: {
    current_user: {
      id: 1099,
      username: "walterhwan",
      email: "walter@gmail.com",
      lastName: "wan",
      firstName: "walter",
      listIds : [233, 21, 928]
    }
  }
}
```
<!-- app.quickdatabasediagrams.com -->
