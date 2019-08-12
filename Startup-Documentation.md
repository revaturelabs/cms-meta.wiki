## The following will walk you through how to get started with development on this application

## **Environment** 
Please have the following downloaded and installed before continuing:
- Java 8, Maven, STS (Or Eclipse but will require additional instructions), Angular CLI, npm, Git, SQL Developer, and RDS

## Generate a Local Database
//https://raw.githubusercontent.com/revaturelabs/cms-content-service/dev/scripts/CMSForceSQL.sql

https://github.com/revaturelabs/cms-content-service/blob/filter-unapproved-content/scripts/CMSForceSQL.sql

## Setup Environment Variables
### Environment Variables
* **DB_URL** - Url connection to the database
* **DB_USER** - Username for the database
* **DB_PASS** - Password for the database
* **EUREKA_URL** - Url to the discovery service

## Clone the project repositories to your local machine:
  1. Install meta (this allows you to run git commands across multiple repos):

     `npm i -g meta`
  2. Create a new directory for your meta project `mkdir: [folder name]`
  3. Initialize a new git repository in your new dir: 

     `cd [folder name]` && `git init` 
  4. Initialize your new repository as a meta repo: 

     `meta init`
  5. Clone the meta repository

     `meta git clone https://github.com/revaturelabs/cms-meta.git`
     
     `cd cms-meta`
  6. Create branches based off dev for each repository.
    
## Set up work-space for STS
   
   1. In STS, got to file -> open projects from file system
   2. Import all projects from cms-meta

### Eureka Default Zone
* Discovery service

### Config Server
* Centralized configuration

### Zuul Default Zone
* You'll want to set your Zuul's defautZone to wherever you are hosting your Eureka(discovery) server.

### Application Server (CMSForce)
* Content service
## Run the services:
  - If you set up windows, or OS environment variables, you will have to restart STS for it to have access to the OS environment variables if STS was running during setup.
  - In STS, all of the services must be ran as a Spring Boot App
   1. Run -> Run Configurations -> Profile: local -> Apply for all 4 services
   2. Run Eureka Discovery Service
   3. Run Config Server
   4. Run Zuul Gateway Service
   5. Run Content Service

## Run the Angular front end
  1. In a command line, navigate to the frontend directory of cms-meta
  2. Install the dependencies:
    
     `npm install`

  3. Run the Angular development server

     `ng serve` 

  4. In your browser, navigate to http://localhost:4200/
