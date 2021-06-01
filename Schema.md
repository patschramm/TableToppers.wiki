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
-   index on `username`, `unique: true`
-   index on `email`, `unique: true`
-   index on `session_token`, `unique: true`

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
| `opening` | integer | not null |
| `closing` | integer | not null |
| `price_range` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   business has many reviews
-   business has many categories
-   index on `name`, `unique: true`
-   index on `category_id`, `foreign key` points to `categories` table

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
-   index on `user_id`, `foreign key` points to `users` table
-   index on `business_id`, `foreign key` points to `businesses` table

`categories`
-------------------------------------------------------------------------------

| Column Name | DataType | Info |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `name` | string | not null, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   category has many businesses
-   index on `business_id`, `foreign key` points to `businesses` table

`business_categories`
---------------------

| Column Name | DataType | Info |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `category_id` | integer | not null, indexed, foreign key |
| `business_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   join table belongs to a business
-   join table belongs to a category