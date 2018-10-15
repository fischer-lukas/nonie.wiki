# Specifications for prototype
## Scope
* 2 different users can be registered
* 2 different cloud services can be registered per user
* Files from both cloud services are displayed in a dashboard
* 1 file can be uploaded to each of the services
* 1 file can be downloaded from each services
* PDF preview is available
* The content of the dashboard is loaded / reloaded on click

### Additional goals
* Preview is also available for the following files
  * Word
  * Excel
  * PowerPoint
  * Markdown
  * JPG / PNG / GIF

## Technological stack
### Backend
- Databaselayer: MySQL
- Backend: Symfony

### Frontend
* Twig Templates from Symfony
* CSS Framework Bootstrap 4.1
* jQuery 3.3.1

## Timetable
### 2018-10-15
* Following points are defined in documentation
   * Scope
   * Technological stack
   * Timetable
   * Acceptance criteria

### 2018-10-21
* Frontend shows welcome page
* Backend has CRUD operations implemented and are working with database

### 2018-12-24
* Prototype is implemented and every acceptance criteria is reached
* All points under "Scope" are executable

## Acceptance criteria
- [ ] Create two different users with e-mail address and password (Without Mail Check)
- [ ] Connect google drive & Dropbox
- [ ] Read from both clouds
- [ ] Upload to both clouds
- [ ] Download specific file (incl. folder?)
- [ ] PDF Preview is Supported (By link of external services)
- [ ] Dashboard