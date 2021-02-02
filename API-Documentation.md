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
