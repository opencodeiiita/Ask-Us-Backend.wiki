## Database Schema

### User 

| Field    | Data Type | Required |
| -------- | --------- | -------- |
| first_name | String | true |
| last_name | String | true |
| username | String | true |
| email | String | true |
| password | String | true |
| password2 | String | true |

### Question

| Field  | Data Type | Required |
| ------ | --------- | -------- |
| title | String | true |
| description   | String | true |
| date_posted | DateTime | false |
| no_of_answers | Integer | false |
| no_of_upvotes | Integer | false |
| author | Integer | false |

### Answer

| Field  | Data Type | Required |
| ------ | --------- | -------- |
| question | Integer | false |
| answer_text | String | true |
| date_posted | DateTime | false |
| no_of_upvotes | Integer | false |
| no_of_Downvotes | Integer | false |
| author | Integer | false |

### Profile

| Field  | Data Type | Required |
| ------ | --------- | -------- |
| user | Integer | false |
| profile_img |Image| false |

Profile has a one-to-one relationship with User. This means that a user can have only one profile associated to it and vice-versa. If a user is deleted then its profile is also deleted, however reverse is not true.

Question and Answer have a Foreign key relation with User via the `author` field. Answer also has a Foreign key relation with Question via the `question` field.

All the database tables have an implicit field `id` which acts as the primary key. The foreign key fields stores this `id` field to establish the relationship.