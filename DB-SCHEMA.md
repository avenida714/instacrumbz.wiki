## Database Schema 

![image](https://user-images.githubusercontent.com/14317966/190677803-56ba8b8f-845d-4850-8039-34b7ce3d305a.png)


```
Table Users {
    id integer [primary key]
    username varchar(50)
    email varchar 
    name varchar(50)
    bio varchar(500)
    gender varchar
    cellphone integer
    profile_img varchar
    hashed_password varchar
    created_at datetime
    updated_at datetime
}

Table Posts {
    id integer [primary key]
    preview_img varchar(255)
    caption text(255)
    location varchar
    owner_id integer [ref: > Users.id]
    created_at datetime
    updated_at datetime
}

Table Comments {
    id integer [primary key]
    comment varchar(2000)
    user_id integer [ref: > Users.id]
    post_id integer [ref: > Posts.id]
    created_at datetime
    updated_at datetime
}

Table Followers {
    id integer [primary key]
    user_id integer [ref: > Users.id]
    follows_id integer [ref: > Users.id]
}

Table Likes {
  id integer [primary key]
  user_id integer [ref: > Users.id]
  post_id integer [ref: > Posts.id]
}
```