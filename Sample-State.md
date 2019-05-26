```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'myusername',
        email: 'email@email.com',
        avatar_url: 'pic.svg'
        watched_cards: [1,2,3]
        card_memberships: [1,2,3],
        teams: [1,2,3],
        activities: [1,2,3],
        recent_boards: [1,2,3],
        starred_boards: [1,2,3]
      }
    },
    teams: {
      1: {
        id: 1,
        title: 'myteam',
        user_id: 1,
        members: [1,2,3]
      }
    },
    boards: {
      1: {
        id: 1,
        title: 'my board',
        user_id: 1,
        visibility: 'private',
        starred: true,
        image: 'img_1,
        members: [1,2,3],
        teams: [1,2,3],
        lists: [1,2,3],
        labels: [1,2,3]
      }
    },
    lists: {
      1: {
        id: 1,
        title: 'my list',
        board_id: 1,
        cards: [1,2,3]
      }
    }
    cards: {
      1: {
        id: 1,
        title: 'my card',
        description: 'card descrip',
        due_date: '2019-12-12',
        reminder_date: '2019-12-01',
        cover_url: 'pic.jpg',
        archived: false,
        order: 1,
        list_id: 1,
        comments: [1,2,3],
        labels: [1,2,3],
        members: [1,2,3],
        watchers: [1,2,3],
        voters: [1,2,3],
        activities: [1,2,3],
        checklists: [1,2,3],
        attachments: [1,2,3],
      }
    },
    comments: {
      1: {
        id: 1,
        body: 'my comment',
        card_id: 1,
        user_id: 1
      }
    },
    labels: {
      1: {
        id: 1,
        color: '#ff22dd',
        user_id: 1
      }
    },
    activities: {
      1: {
        id: 1,
        activity_type: 'comment',
        card_id: 1,
        user_id: 1,
      }
    },
    checklists: {
      1: {
        id: 1,
        title: 'my checklist',
        card_id: 1,
        checklist_items: [1,2,3]
      }
    },
    checklist_items: {
      1: {
        id: 1,
        title: 'my checklist',
        checklist_id: 1,
        completed: false
      }
    }
    attachments: {
      1: {
        id: 1,
        url: 'http://pic.jpg',
        type: 'link',
      }
    }
  ui: {
    loading: true,
    nav: {
      boards_menu: false
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    to_be_decided: [],
  },
  session: { id: 25 }
}
```
