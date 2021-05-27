`users`
-------

| Column Name | DataType | Info |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `username` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   user has many reviews

`businesses`
-------------------------------------------------------------------------------

| Column Name | DataType | Info |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `address` | string | not null, unique |
| `city` | string | not null |
| `state` | string | not null |
| `zip_code` | integer | not null |
| `phone` | string | not null |
| `website` | string |  |
| `opening` | datetime | not null |
| `closing` | datetime | not null |
| `price_range` | string | not null |
| `category_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   business has many reviews
-   business has many categories

`reviews`
-------------------------------------------------------------------------

| Column Name | DataType | Info |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `rating` | integer | not null |
| `message` | text | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `business_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   review belongs to a user
-   review belongs to a business

`categories`
-------------------------------------------------------------------------------

| Column Name | DataType | Info |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `name` | string | not null, unique |
| `business_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   category has many businesses