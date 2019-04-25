# Database Schema

### `user`
|   column_name   | data_type |   content   |
|:---------------:|:---------:|:-----------:|
|        id       |  integer  | primary key |
|    first_name   |   string  |   not null  |
|    last_name    |   string  |   not null  |
|      email      |   string  |   not null  |
| password_digest |   string  |   not null  |
|  session_token  |   string  |   not null  |
|     birthday    |   string  |      not null       |
|      gender     |   string  |     not null        |

* index: email, unique

***


### `friend`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|  friender_id  |  integer  |   not null  |
|  friended_id  |  integer  |   not null  |
|  pending  |  boolean  |   not null  |

* index friender_id
* index friended_id

***

### `post`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|  author_id  |  integer  |   not null  |
|     body    |    text   |   not null  |

* index author_id

***

### `comment`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|   author_id   |  integer  |   not null  |
|   post_id   |  integer  |   not null  |
|     body    |    text   |   not null  |

* index author_id
* index post_id 

***

### `like`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|   user_id   |  integer  |   not null  |
|   post_id   |  integer  |             |
|  comment_id |    text   |             |

* index user_id 
* index post_id 
* index comment_id 

***
***

### `message`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|   user_1_id   |  integer  |   not null  |
|   user_2_id   |  integer  |    not null         |

* index user_1_id
* index user_2_id

### `photo`
### `notification`
### `page`
### `story`


