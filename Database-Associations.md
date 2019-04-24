### `User Model`
```ruby
\# User has many friends
has_many: friends,
through:
source: 

\# User has many posts
has_many: :posts,
primary_key: :id,
foreign_key: :author_id,
class_name: :Post 

\# User has many comments
has_many: :comments,
primary_key: :id,
foreign_key: :user_id, 
class_name: :Comment 

\# User has many likes
has_many: :likes,
primary_key: :id,
foreign_key: :user_id, 
class_name: :Like
```

### Friend Model

### Post Model


### Comment Model

### Like Model

