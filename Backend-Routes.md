# Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### `users`
* GET /api/users/:id - returns the user's profile page if setup, otherwise will redirect to an error message
* POST /api/users - sign up
* PATCH /api/users/:id - updates the user's account information
### `session`
* POST /api/session - log in
* DELETE /api/session - log out
### `user_profiles`
* POST /api/user_profiles - create profile
* PATCH /api/user_profiles/:id - edit existing profile
### `user_profile_experiences`
* POST /api/user_profile_experiences - create profile experience
* PATCH /api/user_profile_experiences/:id - edit existing profile experience
### `user_profile_projects`
* POST /api/user_profile_projects- create profile projects
* PATCH /api/user_profile_projects/:id - edit existing profile project
### `user_profile_educations`
* POST /api/user_profile_educations - create profile education
* PATCH /api/user_profile_educations/:id - edit existing profile education
### `companies`
* GET /api/companies/:id - returns the company page if setup and will pull in relevant employee and job information
* POST /api/companies - create company page
* PATCH /api/companies/:id - edit existing company page
### `company_employees`
* POST /api/company_employees - create company-employee joins relationship
### `jobs`
* GET /api/jobs- returns a list of jobs that may be filtered
* GET /api/jobs/:id - returns the job posting and accompanying applications if viewed by the posting's creator
* POST /api/jobs- create job posting
* PATCH /api/jobs/:id - edit existing job posting
* DELETE /api/jobs/:id - edit existing job posting
### `applications`
* POST /api/applications - create a new application