# Backend Routes

## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

- `POST /api/users`- sign up
- `PATCH /api/users/:id`- update a user

### `session`

- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `users`

- `GET /api/users`- sign up

### `teams`

- `GET /api/users/:user_id/teams`- teams for a given user
- `GET /api/teams`- teams belonging to logged in user
- `POST /api/teams`- create a team for logged in user
- `PATCH /api/teams/:id`- update a team
- `DELETE /api/teams/:id/`- delete a team
- `GET /api/teams/:team_id/members`- members of a team
- `POST /api/teams/:team_id/members`- add a member to a team
- `DELETE /api/teams/:team_id/members/:id`- remove a member from a team

### `boards`

- `GET /api/users/:user_id/boards`- boards for a given user
- `POST /api/boards`- create a board for the logged in user
- `POST /api/boards/:id/star`- star a board for the logged in user
- `POST /api/boards/:id/unstar`- unstar a board for the logged in user
- `GET /api/boards/:id`- get a board
- `PATCH /api/boards/:id`- update a board
- `DELETE /api/boards/:id/`- delete a board
- `GET /api/boards/:board_id/shares`- members sharing a board
- `POST /api/boards/:board_id/shares`- add a member to a board
- `DELETE /api/boards/:board_id/shares/:id`- remove a member from a board

### `lists`

- `GET /api/boards/:board_id/lists`- lists for a board
- `POST /api/boards/:board_id/lists`- add a list to a board
- `DELETE /api/lists/:id`- delete a list

### `cards`

- `GET /api/lists/:list_id/cards`- cards for a list
- `POST /api/lists/:list_id/cards`- add a card to a list
- `PATCH /api/cards/:id`- update a card
- `DELETE /api/cards/:id`- delete a card

### `comments`

- `GET /api/cards/:card_id/comments`- comments for a card
- `POST /api/cards/:card_id/comments`- add a comment to a card
- `PATCH /api/comments/:id`- update a comment
- `DELETE /api/comments/:id`- delete a comment

### `labels`

- `GET /api/labels`- labels
- `POST /api/cards/:card_id/labels`- add a label to a card
- `DELETE /api/cards/:card_id/labels/:id`- remove a label from a card

### `card_members`

- `GET /api/cards/:card_id/members`- members of a card
- `POST /api/cards/:card_id/members/:id`- add a member to a card
- `DELETE /api/cards/:card_id/members/:id`- remove a member from a card

### `card_watchers`

- `GET /api/cards/:card_id/watchers`- watchers of a card
- `POST /api/cards/:card_id/watchers`- add/remove current user as a watcher

### `card_voters`

- `GET /api/cards/:card_id/voters`- voters for a card
- `POST /api/cards/:card_id/voters`- add/remove current users vote from card

### `card_activities`

- `GET /api/cards/:card_id/activities`- activities for a card
- `POST /api/cards/:card_id/activities`- add an activity to a card

### `checklists`

- `GET /api/cards/:card_id/checklists`- checklists for a card
- `POST /api/cards/:card_id/checklists`- add a checklist to a card
- `DELETE /api/checklists/:id`- delete a checklist

### `checklist_items`

- `GET /api/checklists/:checklist_id/items`- items for a checklist
- `POST /api/checklists/:checklist_id/items`- add an item to a checklist
- `PATCH /api/items/:id`- update an item
- `DELETE /api/items/:id`- delete an item

### `attachments`

- `GET /api/cards/:card_id/attachments`- attachments for a card
- `POST /api/cards/:card_id/attachments`- add an attachment to a card
- `DELETE /api/attachments/:id`- delete a attachment
