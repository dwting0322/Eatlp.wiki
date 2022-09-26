```
### Table Users {
###   id interger [pk]
###   first_name varchar
###   last_name varchar
###   email varchar [not null, unique]
###   hashed_password varchar
###   profile_img varchar
###   created_at datetime
###   updated_at datetime
### }

### Table Businesses {
###   id interger [pk]
###   owner_id interger
###   address varchar 
###   phone varchar
###   city varchar
###   state varchar
###   country varchar
###   zipcode integer
###   lat decimal
###   lng decimal
###   name varchar
###   description varchar
###   price decimal
###   created_at datetime
###   updated_at datetime
### }

### Table Comments {
###   id interger [pk] 
###   user_id interger
###   business_id interger
###   comment varchar
###   stars interger
###   created_at datetime
###   updated_at datetime
### }

### Table Images {
###   id interger [pk] 
###   url varchar
###   user_id interger
###   comment_id interger 
###   business_id interger 
### }
###   
### Table likes {
###    id interger [pk]
###    user_id interger
###    business_id interger
### }
###   

### Ref: "Users"."id" < "Businesses"."owner_id"

### Ref: "Businesses"."id" < "likes"."business_id"

### Ref: "Users"."id" < "likes"."user_id"

### Ref: "Users"."id" < "Comments"."user_id"

### Ref: "Businesses"."id" < "Comments"."business_id"

### Ref: "Users"."id" < "Images"."user_id"

### Ref: "Businesses"."id" < "Images"."business_id"

### Ref: "Comments"."id" < "Images"."comment_id"
```