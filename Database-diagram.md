![image](https://user-images.githubusercontent.com/8968171/205999912-cd0f7472-678d-4e53-a012-75975b37b004.png)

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
| user_id | NOT NULL, FOREIGN KEY |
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
| categiry_id | NOT NULL, FOREIGN KEY |

## categories

| Column | Constraints |
| --- | ----------- |
| name | NOT NULL |

## reviews

| Column | Constraints |
| --- | ----------- |
| user_id | NOT NULL, FOREIGN KEY |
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
| user_id | NOT NULL, FOREIGN KEY |

## order_item

| Column | Constraints |
| --- | ----------- |
| order_id | NOT NULL, FOREIGN KEY |
| product_id | NOT NULL, FOREIGN KEY |
| price | NOT NULL |

## All tables

| Column | Constraints |
| --- | ----------- |
| created_at | NOT NULL |
| updated_at | NOT NULL |