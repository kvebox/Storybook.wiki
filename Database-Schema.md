# Database Schema

### Users
{| class="wikitable"
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Column Name
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Data Type
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Content
|-
| style="text-align: center; font-family:serif !important;;" | id
| style="text-align: center; font-family:serif !important;;" | integer
| style="text-align: center; font-family:serif !important;;" | primary key
|-
| style="text-align: center; font-family:serif !important;;" | first_name
| style="text-align: center; font-family:serif !important;;" | string
| style="text-align: center; font-family:serif !important;;" | not null
|-
| style="text-align: center;" | last_name
| style="text-align: center;" | string
| style="text-align: center;" | not null
|-
| style="text-align: center;" | email
| style="text-align: center;" | string
| style="text-align: center;" | not null
|-
| style="text-align: center;" | password_digest
| style="text-align: center;" | string
| style="text-align: center;" | not null
|-
| style="text-align: center;" | session_token
| style="text-align: center;" | string
| style="text-align: center;" | not null
|-
| style="text-align: center; font-family:serif !important;;" | gender
| style="text-align: center; font-family:serif !important;;" | string
| style="text-align: center; font-family:Tahoma, Geneva, sans-serif !important;;" | 
|-
| style="text-align: center;" | birthday
| style="text-align: center;" | string
| style="text-align: center;" | 
|}

### Friends
{| class="wikitable"
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Column Name
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Data Type
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Content
|-
| style="text-align: center; font-family:serif !important;;" | id
| style="text-align: center; font-family:serif !important;;" | integer
| style="text-align: center; font-family:serif !important;;" | primary key
|-
| style="text-align: center; font-family:serif !important;;" | friender_id
| style="text-align: center; font-family:serif !important;;" | integer
| style="text-align: center; font-family:serif !important;;" | not null
|-
| style="text-align: center;" | friended_id
| style="text-align: center;" | integer
| style="text-align: center;" | not null
|}


### Posts
{| class="wikitable"
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Column Name
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Data Type
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Content
|-
| style="text-align: center; font-family:serif !important;;" | id
| style="text-align: center; font-family:serif !important;;" | integer
| style="text-align: center; font-family:serif !important;;" | primary key
|-
| style="text-align: center; font-family:serif !important;;" | author_id
| style="text-align: center; font-family:serif !important;;" | integer
| style="text-align: center; font-family:serif !important;;" | not null
|-
| style="text-align: center;" | body
| style="text-align: center;" | text+
| style="text-align: center;" | 
|}

### Comments
{| class="wikitable"
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Column Name
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Data Type
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Content
|-
| style="text-align: center; font-family:serif !important;;" | id
| style="text-align: center; font-family:serif !important;;" | integer
| style="text-align: center; font-family:serif !important;;" | primary key
|-
| style="text-align: center; font-family:serif !important;;" | user_id
| style="text-align: center; font-family:serif !important;;" | integer
| style="text-align: center; font-family:serif !important;;" | not null
|-
| style="text-align: center;" | post_id
| style="text-align: center;" | integer
| style="text-align: center;" | not null
|-
| style="text-align: center;" | comment_id
| style="text-align: center;" | integer
| style="text-align: center;" | 
|}

### Likes
{| class="wikitable"
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Column Name
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Data Type
! style="text-align: center; font-weight:bold; font-family:serif !important;;" | Content
|-
| style="text-align: center; font-family:serif !important;;" | id
| style="text-align: center; font-family:serif !important;;" | integer
| style="text-align: center; font-family:serif !important;;" | primary key
|-
| style="text-align: center;" | user_id
| style="text-align: center;" | integer
| style="text-align: center;" | 
|-
| style="text-align: center;" | post_id
| style="text-align: center;" | integer
| style="text-align: center;" | 
|-
| style="text-align: center;" | comment_id
| style="text-align: center;" | integer
| style="text-align: center;" | 
|}


