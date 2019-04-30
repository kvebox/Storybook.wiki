# Database Schema

### `users`
|   column_name   | data_type |   content   |
|:---------------:|:---------:|:-----------:|
|        `id`       |  integer  | primary key |
|    `first_name`   |   string  |   not null  |
|    `last_name`    |   string  |   not null  |
|      `email`      |   string  |   not null, unique, indexed  |
| `password_digest` |   string  |   not null  |
|  `session_token`  |   string  |   not null, unique, indexed  |
|     `birthday`    |   string  |      not null       |
|      `gender`     |   string  |     not null        |
|      `bio`     |   text  |             |
|      `created_at`     |   datetime  |     not null        |
|      `updated_at`     |   datetime  |     not null        |

* index on `email`, unique: true
* index on `session_token`, unique: true

***


### `friends`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      `id`     |  integer  | primary key |
|  'friender_id'  |  integer  |   not null  |
|  'friended_id'  |  integer  |   not null  |
|      `created_at`     |   datetime  |     not null        |
|      `updated_at`     |   datetime  |     not null        |

* index `friender_id`, `friended_id`
* (`[friender_id, friended_id]`), unique: true
* `friender_id` references `users`
* `friended_id` references `users`

***


### `friend_requests`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      `id`     |  integer  | primary key |
|  `requestor_id`  |  integer  |   not null, indexed, foreign key  |
|  `requested_id`  |  integer  |   not null, indexed, foreign key  |
|      `created_at`     |   datetime  |     not null        |
|      `updated_at`     |   datetime  |     not null        |

* index on `[requestor_id, requested_id]`
* (`[requestor_id, requested_id]`), unique: true
* `requestor_id` references `users`
* `requested_id` references `users`
***

### `posts`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      `id`     |  integer  | primary key |
|  `author_id`  |  integer  |   not null, indexed, foreign key  |
|     `body`    |    text   |   not null  |
|      `created_at`     |   datetime  |     not null        |
|      `updated_at`     |   datetime  |     not null        |

* index `author_id`
* `author_id` references `users`

***

### `comments`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      `id`     |  integer  | primary key |
|   `author_id`   |  integer  |   not null, indexed, foreign_key  |
|   `post_id`   |  integer  |   not null, indexed, foreign_key  |
|     `body`    |    text   |   not null  |
|      `created_at`     |   datetime  |     not null        |
|      `updated_at`     |   datetime  |     not null        |

* index `author_id`
* index `post_id`
* `author_id` references `users`
* `post_id` references `posts` 

***

### `likes`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      `id`     |  integer  | primary key |
|   `user_id`   |  integer  |   not null, indexed, foreign key  |
|   `post_id`   |  integer  |     indexed, foreign key        |
|  `comment_id` |    text   |      indexed, foreign key       |
|  `photo_id` |    text   |       indexed, foreign key      |
|      `created_at`     |   datetime  |     not null        |
|      `updated_at`     |   datetime  |     not null        |

* index `[user_id, post_id, photo_id, comment_id]`
* `user_id` references `users`
* `post_id` references `posts`
* `comment_id` references `comments`
* `photo_id` references `photos`

### `albums`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      `id`     |  integer  | primary key |
|   `author_id`   |  integer  |   not null, indexed, foreign key  |
|      `created_at`     |   datetime  |     not null        |
|      `updated_at`     |   datetime  |     not null        |


* index `author_id`

### `photos`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      `id`     |  integer  | primary key |
|   `album_id`   |  integer  |   not null, indexed, foreign key  |
|      `created_at`     |   datetime  |     not null        |
|      `updated_at`     |   datetime  |     not null        |


* index `album_id`
* `album_id` references `albums`

***
***

### `messages`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|   user_1_id   |  integer  |   not null  |
|   user_2_id   |  integer  |    not null         |

* index user_1_id
* index user_2_id


### `notification`
### `page`
### `story`


