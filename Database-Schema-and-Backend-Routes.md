![db-schema](https://github.com/londelidess/shopping-website/blob/main/images/db-schema.png)

## Authentication

* Users can check if they're authenticated.
  - `GET api/auth`

* Users can log in.
  - `POST api/auth/login`

* Users can log out.
  - `POST api/auth/logout`

* Users can sign up.
  - `POST api/auth/signup`

* An unauthorized endpoint to handle authentication failures.
  - `POST api/auth/unauthorized`

---

## Session

* Users can view all users.
  - `GET api/posts`

* Users can retrieve a specific user by their ID.
  - `GET api/users/<id>`

---


## Products

* Users can view all products.
  - `GET api/products`

* Users can retrieve a specific product by its ID.
  - `GET api/products/<product_id>`

* Users can view all categories of products.
  - `POST api/products/categories`

* Users can create a product.
  - `POST api/products`

* Users can update a specific product by its ID.
  - `PUT api/products/<product_id>`

* Users can delete a specific product by its ID.
  - `DELETE api/products/<product_id>`


## Shopping Cart

* Users can view all products in their cart.
  - `GET api/shoppingcarts`

* Users can add a product to their cart.
  - `POST api/shoppingcarts`

* Users can clear all products from their cart.
  - `DELETE api/shoppingcarts/clear`

* Users can remove a product from their cart.
  - `DELETE api/shoppingcarts/<product_id>`

* Users can update product quantity in their cart.
  - `PUT api/shoppingcarts/<product_id>`

* Users can complete a transaction/purchase.
  - `POST api/shoppingcarts/checkout`



---

## Past Orders

* Users can reorder a past order.
  - `POST api/shoppingcarts/orders/<order_id>/reorder`


* Users can view all their past orders.
  - `GET api/shoppingcarts/orders`


---

## Search

* Users can search for products.
  - `GET api/search?query=<search_term>`



---

## Reviews

* Users can retrieve all reviews for a specific product.
  - `GET api/reviews/<product_id>`

* Users can create a review for a specific product.
  - `POST api/reviews/<product_id>`

* Users can update their review for a specific product by review ID.
  - `PUT api/reviews/<review_id>`

* Users can delete their review from a specific product by review ID.
  - `DELETE api/reviews/<review_id>`

---
## Tables
```
# users
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| username            | varchar       | not null, unique                                      |
| email               | varchar       | not null, unique                                      |
| hashed_password     | varchar       | not null                                              |
| profile_image_url   | varchar       |                                                       |
--------------------------------------------------------------------------------------------|
```
Relationships:
| products        | relationship | one-to-many with Product  |
| reviews         | relationship | one-to-many with Review   |
| favorites       | relationship | one-to-many with Favorite |
| transactions    | relationship | one-to-many with Transaction |
| shopping_carts  | relationship | one-to-many with ShoppingCart |

# products
```
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| name                | varchar       | not null                                              |
| description         | text          |                                                       |
| price               | decimal       |                                                       |
| post_date           | date          | not null                                              |
| added_by_user_id    | integer       | not null, foreign key (references User)               |
| category_id         | integer       | not null, foreign key (references Category)            |
--------------------------------------------------------------------------------------------|
```
Relationships:
| reviews         | relationship | one-to-many with Review  |
| favorites       | relationship | one-to-many with Favorite |

# categories
```
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| name                | varchar       | not null, unique                                      |
--------------------------------------------------------------------------------------------|
```

# cart_items
```
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| cart_id             | integer       | not null, foreign key (references ShoppingCart)       |
| user_id             | integer       | not null, foreign key (references User)               |
| product_id          | integer       | not null, foreign key (references Product)            |
| quantity            | integer       |                                                       |
--------------------------------------------------------------------------------------------|
```

# transactions
```
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| user_id             | integer       | not null, foreign key (references User)               |
| timestamp           | DateTime      |                                                       |
| total_amount        | numeric       |                                                       |
--------------------------------------------------------------------------------------------|
``` 

# transaction_items
```
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| transaction_id      | integer       | not null, foreign key (references Transaction)        |
| product_id          | integer       | not null, foreign key (references Product)            |
| quantity            | integer       |                                                       |
| price_at_time_of_purchase | numeric |                                                       |
--------------------------------------------------------------------------------------------|
```

# reviews
```
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| product_id          | integer       | not null, foreign key (references Product)            |
| user_id             | integer       | not null, foreign key (references User)               |
| review_text         | text          |                                                       |
| rating              | integer       |                                                       |
| review_date         | date          |                                                       |
--------------------------------------------------------------------------------------------|
```

# favorites
```
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| user_id             | integer       | not null, foreign key (references User)               |
| product_id          | integer       | not null, foreign key (references Product)            |
--------------------------------------------------------------------------------------------|
```
