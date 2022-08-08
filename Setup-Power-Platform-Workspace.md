# Introduction

This page will show you how to set up Visual Studio workspace in order not only to bring your source code for plugins and web resources but also point-and-click configurations and customization in Power Platform to source control. Having all components and aspect of your solution in source control also help facilitate the deployment process using CI/CD pipelines.

# Prerequisites

1. A Power Apps solution. Learn how to create and work with a solution from [MS Docs](https://docs.microsoft.com/en-us/power-apps/maker/data-platform/solutions-overview?WT.mc_id=DX-MVP-5004717). We will name the solution `CourseManagement` in this demo.
2. Visual Studio 2019 Community or above
   > Visual Studio 2022 should be ok.
   
   With the following extensions:
   1. Microsoft CRM SDK Templates: To use the Deployment Package template. [Link]()
   2. Open Command Line: To run executable files/scripts in VS context menu. [Link](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.OpenCommandLine)
3. A Git repository for your source control. And clone the repo to your local machine. The repo local folder will serve as the `root` folder in the Folder Structure section below.

# Setup Visual Studio Workspace

## Folder structure

We are going to organize our folder to have the below structure. Note that we don't need to create all folders from the beginning but when the project grows, we want to create folders accordingly. The folder names are self-explanatory as you can see hopefully. Also, this is just a preference, you can have a different structure that fits your team and project. 

The idea is we have a convention which will help team members and newcomers. Notice the projects/folders under our main application folder `CourseManagement`, we have a namespace convention that will help us to identify what assembly is for, in which application, and from which publisher.

```
root
├── Development
│   ├── Backend
│   │   ├── CourseManagement
│   │   │   ├── VUS.Course.AzureFunctions
│   │   │   ├── VUS.Course.Data
│   │   │   ├── VUS.Course.DeploymentPackage
│   │   │   ├── VUS.Course.Plugins
│   │   │   ├── VUS.Course.Reports
│   │   │   ├── VUS.Course.Shared
│   │   │   ├── VUS.Course.SolutionPackage
│   │   │   ├── VUS.Course.Tools
│   │   │   ├── VUS.Course.WebResources
│   │   │   ├── VUS.Course.Workflows
│   │   │   │   ├── vus_
│   │   │   │   │   ├── course
│   │   │   │   │   │   ├── img
│   │   │   │   │   │   ├── html
│   │   │   │   │   │   ├── js
│   ├── Frontend
│   │   ├── Portal
│   │   │   ├── VUS.Course.Portal
├── Pipelines
```

## Create Visual Studio solution

First, we will create a blank Visual Studio solution so we can start adding projects to the VS solution.

1. Open Visual Studio > Create a new project
   
   <img src="https://user-images.githubusercontent.com/8686497/183307027-6613de4c-fa82-49a5-b97e-baf6cbf84fb4.png" width="300">

2. Search for `Blank Solution`, select it and click Next
   
   <img src="https://user-images.githubusercontent.com/8686497/183307074-a079e3e6-0745-40d7-a7e3-bfc1dc3f3452.png" width="500">

3. Name the solution as `CourseManagement` and select the location under `root\Development\Backend`

   <img src="https://user-images.githubusercontent.com/8686497/183309063-b5df369c-23ff-4160-8748-b6b4d0ffeb9f.png" width="500">

4. Click `Create`

## Setup Solution Package

The Solution Package is used to store our Power Apps solution configuration and customization as XML files so we can track every change in our system over time when it happens, who makes the change, and relating to which requirement.

We need to export the solution zip file and extract the zip file to the Solution Package folder. However, we don't want to do this process manually every time, so we will use a task runner called `spkl` to automate it.

1. In File Explorer, under `root\Development\Backend\CourseManagement`, create a new folder named `VUS.Course.SolutionPackage`
2. In VS solution explorer, right the solution node > Add Existing Website... > Select the `VUS.Course.SolutionPackage` folder
   > Website project is a special project type that allows us to add an existing folder and show all files under the folder.

   <img src="https://user-images.githubusercontent.com/8686497/183309282-b16b34de-d971-4624-bd2b-8deab214906d.png" width="300">

3. Right-click the `VUS.Course.SolutionPackage` > Manage Nuget Packages...
4. In Nuget Package Manager, click the Browse tab, and search for `spkl`
5. Install `spkl` package

   <img src="https://user-images.githubusercontent.com/8686497/183309349-03c2bf39-7434-4621-a840-a4ce1e2517db.png" width="500">

6. Click the Update tab, empty the search box, and make sure we install the latest version of `Microsoft.CrmSdk.CoreTools` package

   <img src="https://user-images.githubusercontent.com/8686497/183309450-803acc1d-48cb-46b9-82a2-4285e26e2a99.png" width="500">

> There are a few components downloaded from the `spkl` package for different purposes. We will only keep the ones that are needed for Solution Package and ignore/delete the rest.

7. In Git Changes Explorer, right-click the `App_Code` folder > Ignore these local items.

   <img src="https://user-images.githubusercontent.com/8686497/183310710-821a70cd-3c9f-4b3f-bf67-16d84d1d9671.png" width="400">

8. In solution explorer, right-click the `App_Code` folder > Delete.

9. Do the same to the `bin`, ignore the `bin` folder and delete it.




