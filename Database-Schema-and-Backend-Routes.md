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

* Users can create a product.
  - `POST api/products`

* Users can update a specific product by its ID.
  - `PUT api/products/<product_id>`

* Users can delete a specific product by its ID.
  - `DELETE api/products/<product_id>`


## Shopping Cart

* Users can view all products in their cart.
  - `GET api/cart`

* Users can add a product to their cart.
  - `POST api/cart`

* Users can remove a product from their cart.
  - `DELETE api/cart/<product_id>`

* Users can complete a transaction/purchase.
  - `POST api/cart/checkout`

---

## Past Orders

* Users can view all their past orders.
  - `GET api/orders`

* Users can reorder a past order.
  - `POST api/orders/<order_id>/reorder`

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
| added_by_user_id    | integer       | not null, foreign key (references User)               |
| post_date           | date          | not null                                              |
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

# shopping_cart
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| user_id             | integer       | not null, foreign key (references User)               |
--------------------------------------------------------------------------------------------|
```

# cart_items
```
--------------------------------------------------------------------------------------------|
| column name         | data type     | details                                              |
--------------------------------------------------------------------------------------------|
| id                  | integer       | not null, primary key                                 |
| cart_id             | integer       | not null, foreign key (references ShoppingCart)       |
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
| date                | date          |                                                       |
| total_amount        | decimal       |                                                       |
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
| price_at_time_of_purchase | decimal  |                                                       |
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
