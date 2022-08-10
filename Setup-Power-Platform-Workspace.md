# Introduction

This page will show you how to set up Visual Studio workspace in order not only to bring your source code for plugins and web resources but also point-and-click configurations and customization in Power Platform to source control. Having all components and aspect of your solution in source control also help facilitate the deployment process using CI/CD pipelines.

# Prerequisites

1. A Power Apps solution. Learn how to create and work with a solution from [MS Docs](https://docs.microsoft.com/en-us/power-apps/maker/data-platform/solutions-overview?WT.mc_id=DX-MVP-5004717). We will name the solution `CourseManagement` in this demo.
2. Visual Studio 2019 Community or above
   > Visual Studio 2022 should be ok.
   
   With the following extensions:
   1. Microsoft CRM SDK Templates: To use the Deployment Package template. [Link]()
   2. Open Command Line: To run executable files/scripts in VS context menu. [Link](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.OpenCommandLine)
3. [Visual Studio Code](https://code.visualstudio.com/Download)
4. [NodeJs](https://nodejs.org/en/download/)
5. A Git repository for your source control. And clone the repo to your local machine. The repo local folder will serve as the `root` folder in the Folder Structure section below.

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
4. In Nuget Package Manager, click the Browse tab and search for `spkl`
5. Install the `spkl` package

   <img src="https://user-images.githubusercontent.com/8686497/183309349-03c2bf39-7434-4621-a840-a4ce1e2517db.png" width="500">

6. Click the Update tab, empty the search box, and make sure we install the latest version of `Microsoft.CrmSdk.CoreTools` package

   <img src="https://user-images.githubusercontent.com/8686497/183309450-803acc1d-48cb-46b9-82a2-4285e26e2a99.png" width="500">

> There are a few components downloaded from the `spkl` package for different purposes. We will only keep the ones that are needed for Solution Package and ignore/delete the rest.

7. In Git Changes Explorer, right-click the `App_Code` folder > Ignore these local items.

   <img src="https://user-images.githubusercontent.com/8686497/183310710-821a70cd-3c9f-4b3f-bf67-16d84d1d9671.png" width="400">

8. In solution explorer, right-click the `App_Code` folder > Delete.

9. Ignore the `bin` folder.

10. Ignore the `spkl` folder. Because there will be log files created in this folder.

11. In the `spkl` folder we want to keep `pack+import.bat` and `unpack.bat`, select both file, right-click > Git > Add ignored file to source control. Then we can delete the rest.
   - `unpack.bat` will help us download the solution zip file and extract it into our local folder.
   - `pack+import.bat` will help us to pack everything back into a zip file and import it to our environment.
   - Sometimes we just want a zip file without importing it to our environment, we'll create another bat file in the next step for this.

12. Copy/paste the `pack+import.bat` in the `spkl` folder and rename it to `pack.bat`.

13. Open the `pack.bat`, update line 12 to `"%spkl_path%" pack "%cd%\.." %*`

14. Right-click `pack.bat` > Git > Add ignored file to source control

15. Next we will config the spkl tools to work with our solution. See [spkl.json](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.WebResources/spkl.json)
   - Please note the `map` section is where we configure what files spkl should look for in our local folder to match the file in Power Apps solution when we run `pack.bat` to pack the solution into a zip file.

16. Now we can download and extract our Power Apps solution to our folder by right-clicking `unpack.bat` > Execute File

## Setup Plugin Project

1. In Solution Explorer, right-click the solution node > Add > New Project

2. Search for "Class Library (.Net Framework)", select it and click Next

3. Enter project name `VUS.Course.Plugins`, location can be default under `CourseManagement`, make sure we are using `.Net Framework 4.6.2`

   <img src="https://user-images.githubusercontent.com/8686497/183443034-e026ba39-312d-4163-a70e-aa5fa8fde4f6.png" width="500">

4. Install the below Nuget packages:
   - Microsoft.CrmSdk.CoreAssemblies
   - spkl and update the CoreTools package

5. Ignore the `bin` folder

6. Ignore the `spkl` folder

7. In `spkl` folder, select `deploy-plugins.bat`, `instrument-plugin-code.bat`, right-click > Git > Add ignored file to source control. And delete the rest.
   - `deploy-plugins.bat` will deploy all plugins in the project to our environment.
   - `instrument-plugin-code.bat` will decorate existing plugins in the project with configuration from Dataverse.

8. In Solution Explorer, right-click `VUS.Course.Plugins` > Properties > Signing

9. Check "Sign the assembly" > Click the dropdown > New... > Give it a name > uncheck Project my key file with a password > OK

10. Build the project

11. Update `spkl.json`. See [spkl.json](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.Plugins/spkl.json)

## Setup Shared project

1. In Solution Explorer, right-click the solution node > Add > New Project

2. Search for "Shared project", select it and click Next

3. Enter project name `VUS.Course.Shared` > Create

4. Right-click `VUS.Course.Plugins` > Add > Reference

5. In the Reference Manager, select VUS.Course.Shared > OK

### Generate Early Bound classes

1. Open Xrmtoolbox, install and open Early Bound Generator
2. Connect to your environment
3. Configure any entities, option sets, actions we want to generate in the properties panel
   - Make sure we store generated files under the `VUS.Course.Shared` folder
   - See [EarlyboundGenerator.Settings.xml](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.Shared/EarlyboundGenerator.Settings.xml)
4. Save the configuration XML file under the `VUS.Course.Shared` folder

## Setup Web Resource Workspace

1. In File Explorer, under `root\Development\Backend\CourseManagement`, create a new folder named `VUS.Course.WebResources`

2. In VS solution explorer, right the solution node > Add Existing Website... > Select the `VUS.Course.WebResources` folder

3. Install `spkl` Nuget package and update the CoreTools package

4. Ignore `App_Code`, `bin`, `spkl` folders

5. Delete `App_Code`

6. In `spkl` folder, select `deploy-webresourcse.bat` and `download-webresources.bat`, right-click > Git > Add ignored file to source control. Then delete the other files.

7. Configure spkl. see [spkl.json](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.WebResources/spkl.json)

### Setup Typescript

1. Open Visual Studio Code
2. Open folder `VUS.Course.WebResources`
3. Create a new folder `src`
4. Open Terminal using menu Terminal > New Terminal or `` Ctrl+` ``
5. Enter command:

   ```
   npm init -y
   ```
   This will create `package.json` file with default values. `package.json` is used to describe our Typescript package and store all dependent package names.

6. Enter the below commands:

   ```
   npm install typescript @types/xrm save-dev
   npx tsc -init
   ```
   This will download Typescript into our project locally with `save-dev` parameter. Typescript can be installed globally, however, install it locally in our project can be more beneficial because all team members will be able to use a specific version consistently.
   The second command will download the `tsc` command and run it automatically, because we're installing typescript locally not globally. `tsc -init` will create `tsconfig.json` for typescript configuration.
   See [tsconfig.json](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.WebResources/tsconfig.json)

### Install EsLint & Prettier

ESLint is like a spell checker for your code. It helps to identify common errors early.

Prettier is a code formatter which helps to style your code consistently.

1. In Terminal, run this command to install:

   ```
   npm install --save-dev eslint @typescript-eslint/eslint-plugin @typescript-eslint/parser eslint-plugin-react eslint-config-prettier eslint-plugin-prettier prettier
   ```
   This will install the eslint and prettier node modules and their plugins to work with each other nicely.

2. In Visual Studio Code Extension, search and install: ESLint and Prettier
3. Open VS Code Settings `Ctrl+,` > Select Workspace tab > search for "code actions on save" > Click "Edit in settings.json"
4. Add this settings:
   ```
   {
     "editor.codeActionsOnSave": {
      "source.fixAll": true
     }
   }
   ```
   This will make sure our code is formatted whenever we hit Save.

### Install Webpack

1. In Terminal, run the below command:
   
   ```
   npm install webpack webpack-cli webpack-merge ts-loader --save-dev
   ```
2. Configure Webpack by creating the following files in the project folder:
   - [webpack.common.js](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.WebResources/webpack.common.js)
   - [webpack.dev.js](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.WebResources/webpack.dev.js)
   - [webpack.prod.js](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.WebResources/webpack.prod.js)

3. Open `package.json`, update the `scripts` section with below:
   
   ```
   "scripts": {
     "build": "webpack --config webpack.dev.js",
     "start": "webpack --config webpack.dev.js --watch",
     "dist": "webpack --config webpack.prod.js"
   }
   ```

### Install `dataverse-ify`

1. In Terminal, run the below command:

   ```
   npm install dataverse-ify --save
   ```
   `dataverse-ify` is used to generate early bound types and work with Web API.

2. To connect to your environment, run the below command:

   ```
   npx dataverse-auth myorg.crm.dynamics.com
   ```

3. To generate early bound types, run:
   
   ```
   npx dataverse-gen init
   ```
   This will provide a wizard help you select which tables, choices, functions, actions you want to generate. All configuration will be saved to a file `.dataverse-gen.json`. And generated types will be created under `/src/dataverse-gen`

4. To quickly run generation without typing the above command, in `package.json`, add below script to the `scripts` section:
   ```
   "regen": "npx dataverse-gen"
   ```

### Unit test using Jest
1. In Terminal, run the below command to install Jest:
   
   ```
   npm install jest jest-environment-node jest-junit ts-jest xrm-mock @types/jest --save-dev
   ```
2. To configure Jest, add `jest.config.js` to the project folder. See [jest.config.js](https://github.com/khoait/CourseManagementDemo/blob/master/VUS.Course.WebResources/jest.config.js)

3. To configure VS Code debugger, add `launch.json` to `.vscode` folder. See [launch.json]()

4. Install Jest VS Code extension: [Jest extension](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest)

5. Turn off Jest Auto Run, in Settings > Workspace > Jest: Auto Run > Edit in settings.json, add:
   ```
   "jest.autoRun": "off"
   ```

## Setup PCF project

1. In File Explorer, under `root\Development\Backend\CourseManagement`, create a new folder named `VUS.Course.PCF`

2. In VS solution explorer, right the solution node > Add Existing Website... > Select the `VUS.Course.PCF` folder

## Setup Deployment Package
