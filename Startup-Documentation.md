## The following will walk you through how to get started with development on this application

## **Environment** 
Please have the following downloaded and installed before continuing:
- Java 8, Maven, STS (Or Eclipse but will require additional instructions), Angular CLI, npm, Git, SQL Developer, and RDS

## Generate a Local Database
https://github.com/revaturelabs/cms-content-service/blob/filter-unapproved-content/scripts/CMSForceSQL.sql

## Clone the project repositories to your local machine:

  1. Open Git-Bash or similar console
  2. CD into the location you want to set up the project
  3. Install meta (this allows you to run git commands across multiple repositories):

     `npm i -g meta`
  4. Create a new directory for your meta-project `mkdir [folder name]`
  5. Initialize a new git repository in your new dir: 

     `cd [folder name]` && `git init` 
  6. Initialize your new repository as a meta repo: 

     `meta init`
  7. Clone the meta-repository

     `meta git clone https://github.com/revaturelabs/cms-meta.git`
     
     `cd cms-meta`
  
  8. Checkout each repository to dev (except cms-config): 

     `meta git checkout dev`

  9. Create a new branch for each repository:

     in each repository (except cms-config): `git checkout -b [name-of-new-branch]`

     Direct interaction with the dev branch is restricted, 
     so a new branch must be created to interact with existing code.

     There should be one shared branch per feature.  

## Note
You do not need to do the steps for each of these sections. The following instructions are for setting up your *preferred* workspace.

## Set up work-space for VS Code
   1. In VS Code, install the Spring Boot Extension Pack extension.
   2. Run all of the services from the dashboard in the bottom left.

      2a. They will not all succeed. This is fine.
   3. Shut down any services that stayed up and running.
   4. Go to the launch.json file that was generated.
   5. Add `"env":{
       "spring_profiles_active":"local"
       }` to all of the services.

      5a. Change "local" to "test" for the content service.

   6. Run the services in this order: Eureka, Config Server, MicroZ (Zuul), Content Service (may show up as CMSforce).

## Set up work-space for Eclipse
   1. In Eclipse, install the Spring extension.
   2. Right click each service and click 'Run as'.

   2a. If you can't find it, go to Window -> Show View -> Other ... -> search for 'Boot'.
   3. Change the environment variables to have "spring_profiles_active" be set to "local".
      3a. Change "local" to "test" for the content service.
      3b. Right click on project -> open Configuration -> Environment tab -> New... button
   4. Run the services in this order: Eureka, Config Server, MicroZ (Zuul), Content Service (may show up as CMSforce).
    
## Set up work-space for STS
   
   1. In STS, go to file -> open projects from the file system
   2. Import all projects from cms-meta

## Note
Only run the following projects through one IDE.

### Eureka Default Zone
* Discovery service
* Right-click on the service, run as configurations, make sure that it is showing the correct service, navigate to the environment variables tab
* Add **spring_profiles_active** as the name and **local** as the value

### Config Server
* Centralized configuration
* Navigate to the environment variables tab
* Add **spring_profiles_active** - local

### Zuul Default Zone
* You'll want to set your Zuul's defautZone to wherever you are hosting your Eureka(discovery) server.
* Navigate to the environment variables tab
* Add **spring_profiles_active** - local

### Application Server (CMSForce)
* Content service
* Navigate to the environment variables tab
* Add **spring_profiles_active** - local

### Setup Content Service Environment Variables
Add the following to the environment variables tab:
* **DB_URL** - Url connection to the database

     * [See here for how to format your database URL](https://www.ibm.com/support/knowledgecenter/en/SSEP7J_10.1.1/com.ibm.swg.ba.cognos.vvm_ag_guide.10.1.1.doc/c_ag_samjdcurlform.html)

* **DB_USER** - Username for the database
* **DB_PASS** - Password for the database
* **EUREKA_URL** - Url to the discovery service
* **spring_profiles_active** - local

### Authentication-Service
* User service
* Login and registration features
* Navigate to the environment variables tab
* Add **spring_profiles_active** - local

## Run the services:
  - If you set up windows, or OS environment variables, you will have to restart STS for it to have access to the OS environment variables if STS was running during setup.
  - In STS, all of the services must be ran as a Spring Boot App
   1. Run -> Run Configurations -> Profile: local -> Apply for all 4 services
   2. Run Eureka Discovery Service
   3. Run Config Server
   4. Run Zuul Gateway Service
   5. Run Content Service (again, may go by CMSforce in your IDE)
   6. Run Authentication-Service (batches are not currently (Sep 2019) responsible for Authentication)

## Run the Angular front end
  1. In a command line, navigate to the frontend directory of cms-meta
  2. Install the dependencies:
    
     `npm install`

  3. Run the Angular development server

     `ng serve` 

  4. In your browser, navigate to http://localhost:4200/