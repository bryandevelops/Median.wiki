# Schema

### `Users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| fullname        | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many` association w/ Stories
* `has_many` association w/ Responses

***

### `Stories`

| Column Name | Date Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| body        | text      | not null                       |
| url         | string    | optional                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                        |

* `author_id` references Users
* index on `author_id`
* `belongs_to` association w/ Users
* `has_many` assocation w/ Responses

***

### `Responses`

| Column Name | Date Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| story_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `author_id` references Users
* `story_id` references Stories
* index on `[:author_id, :story_id], unique: true`
* `belongs_to` assocation w/ Users
* `belongs_to` assocation w/ Stories

***

### `Follows`

| Column Name | Date Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| follower_id | integer   | not null, indexed, foreign key |
| followee_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `follower_id` references Users and is the current user
* `followee_id` references Users and is the user about to get followed
* index on `[:follower_id, :followee_id], unique: true`
* **QUESTION: I know I need a `belongs_to` association w/ User and therefore a `has_many followers`, but with two foreign_keys pointing to User how can I make this work? Which is the right foreign key for the association?**

***

### `Claps`

| Column Name | Date Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| story_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references Users
* `story_id` references Stories
* index on `[:user_id, :story_id], unique: true`
* **QUESTION: Any assocations?**

# Additional Questions / Concerns
* Which associations will need the `dependent: destroy` option? How exactly does it work?
* Will the `inverse: of` option be necessary? What exactly does it do?
* Will polymorphic associations be necessary?