
![111](https://user-images.githubusercontent.com/101853690/192581087-877df082-f32a-4b0a-954c-a8397dc94612.png)



```
Table Users {
  id interger [pk]
  first_name varchar
  last_name varchar
  email varchar [not null, unique]
  hashed_password varchar
  profile_img varchar
}

Table Businesses {
  id interger [pk]
  owner_id interger
  address varchar 
  phone varchar
  city varchar
  state varchar
  country varchar
  zipcode integer
  lat decimal
  lng decimal
  name varchar
  description varchar
  price_range varchar
  preview_img varchar
  created_at datetime
  updated_at datetime
}

Table Reviews {
  id interger [pk] 
  user_id interger
  business_id interger
  review varchar
  stars interger
  created_at datetime
  updated_at datetime
}

Table Images {
  id interger [pk] 
  url varchar
  user_id interger
  review_id interger 
  business_id interger 
}
  
Table likes {
   id interger [pk]
   user_id interger
   business_id interger
}
  

Ref: "Users"."id" < "Businesses"."owner_id"

Ref: "Businesses"."id" < "likes"."business_id"

Ref: "Users"."id" < "likes"."user_id"

Ref: "Users"."id" < "Reviews"."user_id"

Ref: "Businesses"."id" < "Reviews"."business_id"

Ref: "Users"."id" < "Images"."user_id"

Ref: "Businesses"."id" < "Images"."business_id"

Ref: "Reviews"."id" < "Images"."review_id"
```
