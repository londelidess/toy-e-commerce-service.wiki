![db-schema](https://github.com/londelidess/shopping-website/blob/main/images/db-schema.png)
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

