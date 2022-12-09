![image](https://user-images.githubusercontent.com/8968171/206809747-3cb9cf6b-6287-4f6a-91de-7ba69d24aefd.png)

# Constraints

## users

| Column | Constraints |
| --- | ----------- |
| display_name | NOT NULL |
| email | NOT NULL, UNIQUE |
| password_hash | NOT NULL |

## products

| Column | Constraints |
| --- | ----------- |
| shop_id | NOT NULL, FOREIGN KEY |
| name | NOT NULL |
| price | NOT NULL |

## product_images

| Column | Constraints |
| --- | ----------- |
| product_id | NOT NULL, FOREIGN KEY |
| url | NOT NULL |
| preview | NOT NULL |

## products_categories

| Column | Constraints |
| --- | ----------- |
| product_id| NOT NULL, FOREIGN KEY |
| category_id | NOT NULL, FOREIGN KEY |

## categories

| Column | Constraints |
| --- | ----------- |
| name | NOT NULL |

## reviews

| Column | Constraints |
| --- | ----------- |
| author_id | NOT NULL, FOREIGN KEY |
| shop_id | (allow null during development), FOREIGN KEY |
| product_id | NOT NULL, FOREIGN KEY |
| rating | NOT NULL |
| review | NOT NULL |

## review_images

| Column | Constraints |
| --- | ----------- |
| review_id | NOT NULL, FOREIGN KEY |
| url | NOT NULL |

## orders

| Column | Constraints |
| --- | ----------- |
| customer_id | NOT NULL, FOREIGN KEY |
| shop_id | NOT NULL, FOREIGN KEY |

## order_items

| Column | Constraints |
| --- | ----------- |
| order_id | NOT NULL, FOREIGN KEY |
| product_id | NOT NULL, FOREIGN KEY |
| price | NOT NULL |

## All tables

| Column | Constraints |
| --- | ----------- |
| created_at | NOT NULL |