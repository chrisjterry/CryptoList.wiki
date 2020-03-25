# Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### `users`
* POST /api/users - sign up
* PATCH /api/users/:id - updates the user's account information
### `session`
* POST /api/session - log in
* DELETE /api/session - log out
### `profiles`
* GET /api/profiles/:id - returns the user's profile page
* POST /api/profiles - create profile
* PATCH /api/profiles/:id - edit existing profile
### `profile_experiences`
* POST /api/profile_experiences - create profile experience
* PATCH /api/profile_experiences/:id - edit existing profile experience
* DELETE /api/profile_experiences/:id - delete a profile experience
### `profile_projects`
* POST /api/profile_projects- create profile projects
* PATCH /api/profile_projects/:id - edit existing profile project
* DELETE /api/profile_projects/:id - delete a profile project
### `profile_educations`
* POST /api/profile_educations - create profile education
* PATCH /api/profile_educations/:id - edit existing profile education
* DELETE /api/profile_educations/:id - delete a profile education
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
### `applications`
* GET /api/applications/:jobId - finds and returns an application based on the jobId and current user
* POST /api/applications - create a new application