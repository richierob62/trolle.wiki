# Database Schema

## `organizations`

| column name  | data type | details                   |
| :----------- | :-------: | :------------------------ |
| `id`         |  integer  | not null, primary key     |
| `title`      |  string   | not null, indexed, unique |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

- index on `title, unique: true`

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `avatar_url`      |  string   |                           |
| `organization_id` |  integer  | not null, indexed         |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `organization_id`
- index on `session_token, unique: true`

## `teams`

| column name       | data type | details               |
| :---------------- | :-------: | :-------------------- |
| `id`              |  integer  | not null, primary key |
| `title`           |  string   | not null, indexed     |
| `organization_id` |  integer  | not null              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

- index on `[organization_id, title], unique: true`

## `boards`

| column name       | data type | details               |
| :---------------- | :-------: | :-------------------- |
| `id`              |  integer  | not null, primary key |
| `title`           |  string   | not null, indexed     |
| `starred`         |  boolean  | default: false        |
| `organization_id` |  integer  | not null              |
| `visibility_id`   |  integer  | not null, indexed     |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

- index on `[organization_id, title], unique: true`
- index on `visibility_id`

## `visibility`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `title`      |  string   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `title, unique: true`

## `team_members`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `team_id`    |  integer  | not null, indexed     |
| `user_id`    |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `[team_id, user_id], unique: true`

## `team_boards`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `team_id`    |  integer  | not null, indexed     |
| `board_id`   |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `[team_id, board_id], unique: true`

## `board_members`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `board_id`   |  integer  | not null, indexed     |
| `user_id`    |  integer  | not null, indexed     |
| `permission` | datetime  | default: 'basic'      |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `[board_id, user_id], unique: true`

## `lists`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `title`      |  string   | not null, indexed     |
| `board_id`   |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `[board_id, title], unique: true`

## `cards`

| column name     | data type | details               |
| :-------------- | :-------: | :-------------------- |
| `id`            |  integer  | not null, primary key |
| `title`         |  string   | not null, indexed     |
| `description`   |  string   |                       |
| `due_date`      |   date    |                       |
| `reminder_date` |   date    |                       |
| `cover_url`     |  string   |                       |
| `archived`      |  boolean  |                       |
| `order`         |  integer  |                       |
| `list_id`       |  integer  | not null, indexed     |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

- index on `list_id`

## `comments`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `card_id`    |  integer  | not null, indexed     |
| `user_id`    |  integer  | not null, indexed     |
| `body`       |   text    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `[card_id, created_at]`
- index on `user_id`

## `labels`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `color`      |  string   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `card_labels`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `card_id`    |  integer  | not null, indexed     |
| `label_id`   |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `card_id`
- index on `label_id`

## `card_members`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `card_id`    |  integer  | not null, indexed     |
| `user_id`    |  integer  | not null, indexed     |
| `watching`   |  boolean  | default: false        |
| `vote`       |  boolean  | default: false        |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `card_id`
- index on `user_id`

## `activity_types`

| column name   | data type | details               |
| :------------ | :-------: | :-------------------- |
| `id`          |  integer  | not null, primary key |
| `description` |  string   |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## `card_activities`

| column name        | data type | details               |
| :----------------- | :-------: | :-------------------- |
| `id`               |  integer  | not null, primary key |
| `card_member_id`   |  integer  | not null, indexed     |
| `activity_type_id` |  integer  | not null, indexed     |
| `description`      |  string   |                       |
| `created_at`       | datetime  | not null              |
| `updated_at`       | datetime  | not null              |

- index on `card_member_id`
- index on `activity_type_id`

## `checklists`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `card_id`    |  integer  | not null, indexed     |
| `title`      |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `card_id`

## `checklist_items`

| column name    | data type | details               |
| :------------- | :-------: | :-------------------- |
| `id`           |  integer  | not null, primary key |
| `checklist_id` |  integer  | not null, indexed     |
| `title`        |  integer  | not null, indexed     |
| `completed`    |  boolean  | default: false        |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

- index on `checklist_id`

## `attachments`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `url`        |  string   | not null              |
| `type`       |  string   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `card_attachments`

| column name     | data type | details               |
| :-------------- | :-------: | :-------------------- |
| `id`            |  integer  | not null, primary key |
| `card_id`       |  integer  | not null, indexed     |
| `attachment_id` |  integer  | not null, indexed     |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

- index on `card_id`
- index on `attachment_id`
