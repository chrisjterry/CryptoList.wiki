## Frontend Routes
Our components are organized as follows:

* `Root`
  - `App`
    - `NavBar`
    - (main component goes here)
    - `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  - `Splash`
* `/login`
  - `SessionForm`
* `/signup`
  - `SessionForm`
* `/users/new`
  - `ProfileForm`
    - `ProfileExperienceForm`
    - `ProfileProjectForm`
    - `ProfileEducationForm`
* `/users/:userId/edit`
  - `ProfileForm`
    - `ProfileExperienceForm`
    - `ProfileProjectForm`
    - `ProfileEducationForm`
* `/users/:userId`
  - `ProfileComponent`
    - `ProfileExperienceComponent`
    - `ProfileProjectComponent`
    - `ProfileEducationComponent`
* `/companies/new`
  - `CompanyForm`
    - `CompanyEmployeesForm`
* `/companies/:companyId/edit`
  - `CompanyForm`
    - `CompanyEmployeesForm`
* `/companies/:companyId`
  - `CompanyComponent`
    - `CompanyEmployeesComponent`
* `/jobs`
  - `JobIndex`
    - `JobIndexItem`
* `/jobs/new`
  - `JobForm`
* `/jobs/:jobId/edit`
  - `JobForm`
* `/jobs/:jobId`
  - `JobComponent`