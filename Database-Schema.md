# Database Schema

### Users
|   Column Name   | Data Type |   Content   |
|:---------------:|:---------:|:-----------:|
|        id       |  integer  | primary key |
|    first_name   |   string  |   not null  |
|    last_name    |   string  |   not null  |
|      email      |   string  |   not null  |
| password_digest |   string  |   not null  |
|  session_token  |   string  |   not null  |
|     birthday    |   string  |             |
|      gender     |   string  |             |

### Friends
| Column Name | Data Type |   Content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|  user_1_id  |  integer  |   not null  |
|  user_2_id  |  integer  |   not null  |

### Posts
| Column Name | Data Type |   Content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|  author_id  |  integer  |   not null  |
|     body    |    text   |   not null  |

### Comments
| Column Name | Data Type |   Content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|   user_id   |  integer  |   not null  |
|   post_id   |  integer  |   not null  |
|     body    |    text   |   not null  |

### Likes
| Column Name | Data Type |   Content   |
|:-----------:|:---------:|:-----------:|
|      id     |  integer  | primary key |
|   user_id   |  integer  |   not null  |
|   post_id   |  integer  |             |
|  comment_id |    text   |             |

### Messages
### Albums
### Notification
### Pages
### Stories


