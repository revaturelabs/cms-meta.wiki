## The following will walk you through how to get started with development on this application

#### Table of Contents
<!-- TOC depthFrom:2 -->
- [0. Environment](#0-environment)
- [1. Clone git repo](#1-clone-git-repo)
- [2. Install Docker](#2-install-docker)
- [3. Generate Local Database](#3-generate-local-database)
- [4. Setup Workspace](#4-setup-workspace)
    - [4.1. Setup VS Code](#41-setup-vs-code)
    - [4.2. Setup Eclipse](#42-setup-eclipse)
- [5. Run Server](#5-run-server)
    - [5.1. Eureka](#31-insert-toc)
    - [5.2. Insert Header Number Sections](#32-insert-header-number-sections)
    - [5.3. Insert TOC](#31-insert-toc)
    - [5.4. Insert Header Number Sections](#32-insert-header-number-sections)

- [4. Configuration](#4-configuration)
    - [4.1. Default Settings](#41-default-settings)
    - [4.2. Unique Settings](#42-unique-settings)
- [5. Contributors](#5-contributors)
- [6. What's New?](#6-whats-new)
- [7. Question](#7-question)
- [8. License](#8-license)
- [9. Links](#9-links)

<!-- /TOC -->
 
# 0. Environment
Please have the following downloaded and installed before continuing:
- Java EE 8, Maven, Eclipse (or STS, which will require installation, but should be more intuitive), Angular CLI, npm, Git, SQL Developer, and RDS

# 1. Clone git repo
1. Open Git-Bash or similar console

2. CD into the location you want to set up the project

3. Install meta (this allows you to run git commands across multiple repositories):

     `npm i -g meta`

4. Create a new directory for your meta-project `mkdir [folder name]`

5. Initialize a new git repository in your new dir: 

     `cd [folder name]` && `git init` 
6. Initialize your new repository as a meta repo: 

     `meta init`

7. Clone the meta-repository and `cd` into it

     `meta git clone https://github.com/revaturelabs/cms-meta.git`
     
     `cd cms-meta`
  
8. Checkout each repository to dev (except cms-config): 

     `meta git checkout dev`

    8a. Wait, what do you mean by 'each repository'?

      [meta git](https://github.com/mateodelnorte/meta "meta project GitHub") is a project for managing multi-project systems and repositories. CMS is a multi-repository project. Hence, the usage of meta.

9. Checkout from the new main branch.

     Direct interaction with the `dev` branch is restricted, 
     so a new branch must be created to interact with existing code.

     Your trainer should have designated a new main branch.

     ```
     git checkout [new-branch-name]
     ```

     Replace `[new-branch-name]` with the new branch name.

10. Create a new branch for each feature:

     All new branches should branch off of the new main branch to avoid merge conflicts.

     in each repository (except cms-config): 
     ```
     git checkout -b [name-of-new-branch]
     ```

     There should be one shared branch per feature.  

# 2. Install Docker

### 1. Windows 10

  1a. Windows 10 Home

  * Here's the [link for Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows/ "Docker Toolbox").

  1b. Windows 10 Pro

  * Go to the [Docker homepage](https://hub.docker.com/?overlay=onboarding "Docker Desktop")

  * Install and enjoy!

### 2. Linux (all flavors)

  * Here's the [guide](https://docs.docker.com/install/linux/docker-ce/ubuntu/ "Docker for Ubuntu guide") for Ubuntu/Debian.

  * Here are the [downloads](https://docs.docker.com/v17.12/install/#cloud "as of September 2019")

### 3. macOS
  * Use the same link for Windows 10 Pro. Nobody in our batch had a Mac.


# 3. Generate Local Database
 0. Note: you can replace `postdb` with whatever you want to call your database image.

 1. Navigate to the CMSforce root folder. Ensure that there is a `scripts` folder.

 2. Build the image

``` 
docker build -t postdb scripts
```

 3. Run the Docker image

``` 
docker run -p 5432:5432 postdb
```

 X. Some additional commands

* List all docker containers

``` 
docker container ls
```

* Stop Docker container `assigned_name`
  Docker assigns a name to each running instance.

``` 
docker container stop assigned_name
```

* Delete Docker image `postdb`

``` 
docker container rm postdb
```


# 4. Setup Workspace

You do not need to do the steps for each of these sections. The following instructions are for setting up your *preferred* workspace. But as you implement features that require going through the full stack, it might be a good idea to set up both Eclipse and VS Code.

## 4.1. Setup VS Code
   1. In VS Code, install the Spring Boot Extension Pack extension.

   2. Run all of the services from the dashboard in the bottom left.

      2a. They will not all succeed. This is fine.

   3. Shut down any services that stayed up and running.

   4. Go to the launch.json file that was generated.

   5. Add `"env":{
       "spring_profiles_active":"local"
       }` to all of the services.

      5a. Change "local" to "test" for the content service.

      5b. If you're still encountering any issues, add the following to launch.json:
      
      ```
      {
           "type": "java",
           "name": "Spring Boot-CMSforceApplication<CMSforce>",
           "request": "launch",
           "cwd": "${workspaceFolder}/content-service",
           "console": "internalConsole",
           "mainClass": "com.revature.cmsforce.CMSforceApplication",
           "projectName": "CMSforce",
           "args": "",
           "env":{
               "spring_profiles_active":"local",
               "DB_URL": "jdbc:postgresql://localhost:5432/projectthree",
               "DB_USER": "projectthree",
               "DB_PASS": "password"
           }
       }
       ```

   6. Run the services in this order: Eureka, Config Server, MicroZ (Zuul), Content Service (may show up as CMSforce).

## 4.2. Setup Eclipse
   1. In Eclipse, install the Spring extension.

   2. Right click each service and click 'Run as'.

      2a. If you can't find it, go to Window -> Show View -> Other ... -> search for 'Boot'.

   3. Change the environment variables to have "spring_profiles_active" be set to "local".

      3a. Change "local" to "test" for the content service.

      3b. Right click on project -> open Configuration -> Environment tab -> New... button

   4. Run the services in this order: Eureka, Config Server, MicroZ (Zuul), Content Service (may show up as CMSforce).
    
## 4.3 Set up STS
  1. In STS, go to File -> Open Projects from the file system

   2. Import all projects from cms-meta

## Note
Only run the following projects through one IDE.

# 5. Run Servers
TL:DR: Eureka -> Config -> Zuul -> Content
## 5.1 Eureka Default Zone
* Discovery service
* Right-click on the service, run as configurations, make sure that it is showing the correct service, navigate to the environment variables tab
* Add **spring_profiles_active** as the name and **local** as the value

## 5.2 Config Server
* Centralized configuration
* Navigate to the environment variables tab
* Add **spring_profiles_active** - local

## 5.3 Zuul Default Zone
* You'll want to set your Zuul's defautZone to wherever you are hosting your Eureka(discovery) server.
* Navigate to the environment variables tab
* Add **spring_profiles_active** - local

## 5.4 Application Server (CMSForce)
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