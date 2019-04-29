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
|      bio     |   text  |             |

* index: email, unique

***


### `friend`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|  friender_id  |  integer  |   not null  |
|  friended_id  |  integer  |   not null  |

* index friender_id
* index friended_id

***


### `friend_requests`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|  requestor_id  |  integer  |   not null  |
|  requested_id  |  integer  |   not null  |

* index requestor_id
* index requested_id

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
|  photo_id |    text   |             |

* index user_id 
* index post_id 
* index photo_id
* index comment_id 

### `album`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|   author_id   |  integer  |   not null  |

* index author_id

### `photo`
|   column_name   | data_type |   content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|   album_id   |  integer  |   not null  |

* index album_id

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


### `notification`
### `page`
### `story`


