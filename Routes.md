
# API Endpoints

## users
## session
## projects


# Frontend routes

category routes
user show page route (that displays what they have backed)
Potentially a form page for creating new projects, rewards, backings, etc.

* GET / StaticPagesController#root - home

# Frontend Routes
* /signup - new user
* /sign in - new session
* /users/:userId - show user, backed projects, rewards, authored projects
* /projects - project list/explore
* /projects/new - create project
* /project/:projectId/edit - edit a project
* /categories/ - browse categories
* /categories/:categoryId - browse a single category

API endpoints

POST /api/users - sign up

projects
GET   api/projects/:projectId - returns a project project
POST  api/projects/:projectId - creates a project
PATCH   api/projects/:projectId - edits a project
DELETE  api/projects/:projectId - deletes a project

users
GET api/users/:userId - returns user information
POST api/users/ - sign up a new user

rewards
GET /api/projects/:projectId/rewards - returns a projects rewards
POST /api/projects/:projectId/rewards - create a new reward

categories
GET /api/projects/:projectId/categories - gets projects categories

pledges

