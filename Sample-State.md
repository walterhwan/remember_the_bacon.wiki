
```js
{
  entities: {
    lists: {
      21: {
        id: 21,
        name: 'shopping list',
        task_ids: [1, 2]
      }
    },
    tasks: {
      1: {
        id: 1,
        list_id: 21,
        description: 'buy some bacon',
        dueDate: '28 Feb 2019',
        estimate: '30',
        completed: false
      },
      2: {
        id: 2,
        list_id: 21,
        description: 'buy some cookies',
        due_date: '20 Feb 2019',
        completed: true
      }
    }
  },
  ui: {
    loading: true
  },
  errors: {
    session: ["Incorrect username or password"],
  },
  session: {
    current_user: {
      id: 1099,
      username: "walterhwan",
      img_url: "/app/assets/images/user/avatar",
      list_ids : [233, 21, 928]
    }
  }
}
```
<!-- app.quickdatabasediagrams.com -->
