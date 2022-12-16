## User sessions

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Log in a user: <code>POST /api/session</code></summary><br>

Request:

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
    "email": "john.smith@gmail.com"
    "password": "secret password"
}
```

  ---

Response:

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "display_name": "John",
  "email": "john.smith@gmail.com",
  "profile_picture_url": "john.png"
}
```

<details>
<summary>Errors</summary><br>
Invalid Credentials

```javascript
Status: 401,
Content-Type: "application/json",
Body:
{
  "message": "Invalid credentials",
  "statusCode": 401
}
```

Body validation errors

```javascript
Status: 400,
Content-type: "application/json",
Body:
{
  "message": "Validation error",
  "statusCode": 400,
  "errors": {
    "credential": "Email is required",
    "password": "Password is required"
  }
}
```
</details>

</details>


<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get the current user: <code>GET /api/session</code></summary><br>

Response:

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "display_name": "John",
  "email": "john.smith@gmail.com",
  "profile_picture_url": "john.png"
}
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">DELETE: Log out the current user: <code>DELETE /api/session</code></summary><br>

Response:

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

</details>

<br>

## Users


<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Sign up a user: <code>POST /api/users</code></summary><br>

Request:

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "display_name": "John",
  "email": "john.smith@gmail.com",
  "password": "secret password"
}
```

  ---

Response:

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "display_name": "John",
  "email": "john.smith@gmail.com",
  "profile_picture_url": "john.png"
}
```

  <details>
<summary>Errors</summary><br>
User already exists with the specified email

```javascript
Status: 403,
Content-Type: "application/json",
Body:
{
  "message": "User already exists",
  "statusCode": 403,
  "errors": {
    "email": "User with that email already exists"
  }
}
```

Body validation errors

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation error",
  "statusCode": 400,
  "errors": {
    "email": "Invalid email",
    "display_name": "Display name is required",
  }
}
```
</details>

</details>

<br>

## Products

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Create a product: <code>POST /api/products</code></summary><br>

Request

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "user_id": 1,
  "name": "Lamb Plush"
  "price": 20.00,
  "description": "Hand woven lamb plush.",
  "categories": [1, 2]
}
```

---

Response

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "user_id": 1,
  "name": "Lamb Plush"
  "price": 20.00,
  "description": "Hand woven lamb plush."
}
```

<details>
<summary>Errors</summary><br>

Body validation error

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "name": "Product name is required",
    "price": "Price is required",
    "description": "Description is required",
  }
}
```

  </details>

</details>

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get a product: <code>GET /api/products/:product_id</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
    {
        "id": 1,
        "shop_id": 1,
        "name": "Woven Holiday Tree"
        "price": 112.57,
        "description": "Hand woven with a variety of shades of green to create a one of a kind holiday tree."
        "shop_rating": 5.0,
        "num_shop_ratings": 700,
        "preview_image": "tree.png"
    }
}
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">UPDATE: Update a product: <code>PUT /api/products/:product_id</code></summary><br>

The user must be logged in to update their account.

Request:

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
    description: "It's a good product"
    name: "UPDATED_NAME"
    preview_image: "null"
    price: "4.55"
}
```

  ---

Response:

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "id": 1,
  "display_name": "John",
  "email": "john.smith@gmail.com",
  "profile_picture_url": "new_john.png"
}
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">DELETE: Delete a product: <code>DELETE /api/products/:product_id</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

</details>

---

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get products: <code>GET /api/products</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
        "id": 1,
        "shop_id": 1,
        "name": "Woven Holiday Tree"
        "price": 112.57,
        "description": "Hand woven with a variety of shades of green to create a one of a kind holiday tree."
        "shop_rating": 5.0,
        "num_shop_ratings": 700,
        "preview_image": "tree.png"
    },
    {
        "id": 1,
        "shop_id": 2,
        "name": "Carrot Plush"
        "price": 7.00,
        "description": "Hand woven carrot plush."
        "shop_rating": 5.0,
        "num_shop_ratings": 100,
        "preview_image": "carrot_plush.png"
    }
]
```

</details>

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get products by keyword: <code>GET /api/products/q=tote&q=leather</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
        "id": 1,
        "shop_id": 1,
        "name": "Tote leather"
        "price": 112.57,
        "description": "Hand woven with a variety of shades of green to create a one of a kind holiday tree."
        "shop_rating": 5.0,
        "num_shop_ratings": 700,
        "preview_image": "tree.png"
    },
    {
        "id": 1,
        "shop_id": 2,
        "name": "Big tote leather"
        "price": 7.00,
        "description": "Hand woven carrot plush."
        "shop_rating": 5.0,
        "num_shop_ratings": 100,
        "preview_image": "carrot_plush.png"
    }
]
```

</details>

<details>
    <summary style="font-size: 18px; font-weight: 500">READ: Get products by category: <code>GET /api/products/category=bag&category=boyfriend</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
        "id": 1,
        "shop_id": 1,
        "name": "Bag"
        "price": 112.57,
        "description": "Hand woven with a variety of shades of green to create a one of a kind holiday tree."
        "shop_rating": 5.0,
        "num_shop_ratings": 700,
        "preview_image": "tree.png"
    },
    {
        "id": 1,
        "shop_id": 2,
        "name": "Backpack"
        "price": 7.00,
        "description": "Hand woven carrot plush."
        "shop_rating": 5.0,
        "num_shop_ratings": 100,
        "preview_image": "carrot_plush.png"
    }
]
```

</details>

<br>




## Product images

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Create an image for a product: <code>POST /api/products/:product_id/images</code></summary><br>

Request

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
    "product_id": 1,
    "url": "tree3.png",
    "preview": false
}
```

---

Response

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 3,
  "product_id": 1,
  "url": "tree3.png",
  "preview": false
}
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get images of a product: <code>GET /api/products/:product_id/images</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
      "id": 1,
      "product_id": 1,
      "url": "tree.png",
      "preview": true
    },
    {
      "id": 2,
      "product_id": 1,
      "url": "tree2.png",
      "preview": false
    },
]
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">DELETE: Delete a product's image: <code>DELETE /api/product_images/:product_image_id</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

</details>

<br>

## Product categories

<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get product categories: <code>GET /api/categories</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
  {
    "id": 1,
    "name": "bag"
  },
  {
    "id": 2,
    "name": "wedding"
  }
]
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get products of category: <code>GET /api/products</code></summary><br>

Params:
> categories: ['bag', 'gift']

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
      "id": 1,
      "user_id": 1,
      "name": "Woven Holiday Tree"
      "price": 112.57,
      "description": "Hand woven with a variety of shades of green to create a one of a kind holiday tree."
      "rating": 5.0,
      "preview_image": "tree.png",
      "categories": [
          {
            "id": 1,
            "name": "bag"
          },
          {
            "id": 2,
            "name": "wedding"
          }
      ]
    }
]
```

</details>

<br>

## Orders

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Create an order: <code>POST /api/orders</code></summary><br>

The user must be logged in. The user_id is inferred from the current session.

Request

```javascript
Content-Type: "application/json",
Body:
{
    "product_ids": [1, 3],
}
```
---

Response

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "order_id": 1,
}
```

</details>

<br>

## Order details

<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get current user's purchases: <code>GET /api/order_details/current</code></summary><br>

Only the user can see their own order details.

Response

```javascript
Status: 200,
Content-Type: "application/json"
Body:
[
    {
        "order_id": 1,
        "price": "28.0000000000",
        "product": {
            "description": "This straw is Personalized order and send me your name Personalized you want Write it down in this bags",
            "id": 1,
            "name": "60%Off customized straw bags Personalized WEDDING GUEST GIFT monogrammed bag bridal shower bags,custom beach bag,straw tote,embroidered bag",
            "num_seller_ratings": 3,
            "preview_image": "https://ducksybucket.s3.amazonaws.com/il_794xN.3099213156_rar7.jpg",
            "price": "28.0000000000",
            "seller": {
                "display_name": "Anna",
                "email": "email@email.com",
                "id": 1,
                "profile_picture": null
            },
            "seller_id": 1,
            "seller_name": "Anna",
            "seller_rating": 4.0
        },
        "product_id": 1,
        "purchase_date": "Wed, 14 Dec 2022 16:12:27 GMT",
        "seller": {
            "display_name": "Anna",
            "email": "email@email.com",
            "id": 1,
            "profile_picture": null
        },
        "seller_id": 1
    },
    {
        "order_id": 1,
        "price": "1000000000.0000000000",
        "product": {
            "description": "Human",
            "id": 3,
            "name": "Jade - not for sale",
            "num_seller_ratings": 3,
            "preview_image": "https://ducksybucket.s3.amazonaws.com/e9d1ea9c-7b4d-11ed-b6d2-06db82a09bcc-Screen_Shot_2022-12-05_at_6.56.17_PM.png",
            "price": "1000000000.0000000000",
            "seller": {
                "display_name": "Anna",
                "email": "email@email.com",
                "id": 1,
                "profile_picture": null
            },
            "seller_id": 1,
            "seller_name": "Anna",
            "seller_rating": 5.0
        },
        "product_id": 3,
        "purchase_date": "Wed, 14 Dec 2022 16:12:27 GMT",
        "seller": {
            "display_name": "Anna",
            "email": "email@email.com",
            "id": 1,
            "profile_picture": null
        },
        "seller_id": 1
    },
]
```

</details>

<br>

## Reviews

<details>
<summary style="font-size: 18px; font-weight: 500">CREATE: Create a review: <code>POST /api/products/:product_id/reviews</code></summary><br>

Request

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "rating": 5.0,
  "review": "It is cute."
}
```

---

Response

```javascript
Status: 201,
Content-Type: "application/json",
Body:
{
  "id": 3,
  "buyer_id": 1,
  "seller_id": 2,
  "product_id": 1,
  "rating": 5.0,
  "review": "It is cute."
}
```

<details>
<summary>Errors</summary><br>
Body validation error

```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "rating": "Rating is required",
    "review": "Review is required",
  }
}
```
<summary>Errors</summary><br>
Authentication errors
```javascript
Status: 400,
Content-Type: "application/json",
Body:
{
    "errors": {
        "message": "Buyer already left a review for this product"
    }
}
```

</details>
</details>

<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get reviews by review id: <code>GET /api/reviews/:reviewId</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[{
    "buyer_id": 2,
    "id": 64,
    "product_id": 1,
    "rating": 2,
    "review": "It's very nice",
    "seller_id": 1
}]
```
</details>

<details>
<summary style="font-size: 18px; font-weight: 500">UPDATE: Edit a review: <code>PUT /api/reviews/:review_id</code></summary><br>
Request

```javascript
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "rating": 4.0,
  "review": "It is cute. Edit: It shrunk a lot in the wash."
}
```

Response

```javascript
Status: 200,
Content-Type: "application/x-www-form-urlencoded",
Body:
{
  "rating": 4.0,
  "review": "It is cute. Edit: It shrunk a lot in the wash."
}
```

</details>

<details>
<summary style="font-size: 18px; font-weight: 500">DELETE: Delete a review: <code>DELETE /api/reviews/:review_id</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

</details>

---

<details>
<summary style="font-size: 18px; font-weight: 500">READ: Get reviews of a product: <code>GET /api/products/:product_id/reviews</code></summary><br>

Response

```javascript
Status: 200,
Content-Type: "application/json",
Body:
[
    {
        "buyer_id": 3,
        "id": 2,
        "product_id": 1,
        "rating": 5,
        "review": "This is the perfect little bag for summer! It fits a lot and still looks stylish! I’m so glad I found this!",
        "seller_id": null
    },
    {
        "buyer_id": 4,
        "id": 3,
        "product_id": 1,
        "rating": 3,
        "review": "I'll start by saying that I was pleased with my bags when they arrived. Shipping was pretty quick, but the packaging was essentially a tarp wrapped around the bags and duct taped. My biggest issue was communication. I ordered 5 bags for myself and my bridesmaids for my upcoming wedding and wanted personalized writing on the bags. Nowhere in the listing did it indicate that there was a character limit, or that I would be upcharged for a larger bag if I exceeded that character limit. I actually used a phrase that is advertised in one of the listing pictures, but was informed there would be an additional surcharge because the writing wouldn't fit. Ultimately, I had to pay an extra $24 for 3 larger bags, but the seller did use the same larger bag for my 2 remaining items for free. Just be aware of this when placing your order.",
        "seller_id": null
    },
    {
        "buyer_id": 5,
        "id": 4,
        "product_id": 1,
        "rating": 4,
        "review": "Only complaint is that the text is not centered on the bag - is pretty 'left justified'. Otherwise, super adorable product and fast shipping.",
        "seller_id": null
    }
]
```

</details>

<br>
