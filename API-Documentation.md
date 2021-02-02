The ChoreScore API is organized around REST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:
* [Users](#USERS)
* [Tables](#TABLES)
* [Reviews](#REVIEWS)
* [Messages](#MESSAGES)
<br>

## USERS
Endpoints for the Users resource:
* Log In - `POST /api/session`
* Sign Up - `POST /api/users`
* Log Out - `DELETE /api/session`
* Retrieve Single User - `GET /api/users/:id`
* Delete User - `DELETE /api/users/:id`
* Edit User = `PUT /api/users/:id`
<br>

## TABLES
Endpoints for the Tables resource:
* Retrieve All Tables - `GET /api/tables`
* Retrieve Single Table - `GET /api/tables/:id`
* Delete Table - `DELETE /api/tables/:id`
* Edit Table = `PUT /api/tables/:id`
<br>

## REVIEWS
Endpoints for the Reviews resource. There are two types of reviews, Player and Table:
* Retrieve All Player Reviews - `GET /api/reviews/players`
* Retrieve All Table Reviews - `GET /api/reviews/tables`
* Retrieve Single Player Review - `GET /api/reviews/players/:id`
* Retrieve Single Table Review - `GET /api/reviews/tables/:id`
* Delete Player Review - `DELETE /api/reviews/players/:id`
* Delete Table Review - `DELETE /api/reviews/table/:id`
* Edit Player Review = `PUT /api/reviews/players/:id`
* Edit Table Review = `PUT /api/reviews/tables/:id`
<br>
