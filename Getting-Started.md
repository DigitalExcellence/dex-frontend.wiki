# How to start working on the application
In this wiki we are going to explain the first steps you need to take for developing with Angular, getting the DeX application to work, and finally how to develop for the application. 

**What are we going to do:**
1. Setting up the local environment and workspace for Angular
2. Cloning the repository and installing packages
3. Working on the application
4. _(Optional)_ Running the backend services


## Setting up the local environment and workspace for Angular
For your local environment and workspace you will need to install a few things first:

 1. An IDE of your choice
 2. Node.js
 3. an NPM package manager
 4. Configure Visual Studio Code

Follow the steps on [https://angular.io/guide/setup-local](https://angular.io/guide/setup-local) to complete your setup. Make sure to test if you are able to create and open an application before you go to the next step.

## Cloning the repository and installing packages
First we need to make sure you've got Git installed to be able to run Git commands. If you need to install Git, follow the steps on:[https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

On your device of choice, navigate to the folder in which you would like to clone the repository. Once in the right folder, open your terminal of choice and clone the repository by using the following command.

1. Clone the repo
```sh
git clone https://github.com/DigitalExcellence/dex-frontend.git
```
2. Install NPM packages
```sh
npm install
```
3. Open the folder with VS Code
4. Open new terminal `CTRL + SHIFT + ~`
4. Serve the application with the Angular CLI
```sh
npm start
```

## Configure Visual Studio Code
The recommended editor for this project is Visual Studio Code. The following extensions are mandatory to use during developing: 

* [TS Lint](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-typescript-tslint-plugin)
* [Angular Language Service](https://marketplace.visualstudio.com/items?itemName=Angular.ng-template)

The following list contains recommended plugins: 
[Recommended plugins](https://gist.github.com/rubenb994/ddb33b7ca3139441c6b5f38f9d2b437f)

The extensions can be imported with the use of the Visual Studio Code plugin [Settings Sync](https://marketplace.visualstudio.com/items?itemName=Shan.code-settings-sync)

## Running the backend services
To learn how to run the backend services please refer to [this](https://github.com/DigitalExcellence/dex-backend/wiki/Getting-Started) wiki article.