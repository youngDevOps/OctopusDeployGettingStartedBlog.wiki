# First Deployment

## Introduction

Welcome to your first deployment with Octopus Deploy. In this section, you will configure your first deployment to run Hello (plus your first name)

## Configuration

For your first configuration. You should get this welcome screen:

(Add Welcome Screenshot)

Click create your first environments.

### Environments 

- If it isn't your first time or you have already clicked off the screen. You can find environments within the Environments tab.

(Welcome Screenshot)

- Click the Add Environment button
- Give your environment a name. For example test or dev

(Name Screenshot)

- You can further configure your environment below if you wish

(Screenshot)

### Projects

-Navigate to the projects tab.

(Screenshot) 
- Click Add Project
- Give your project a name. For example Hello World

(Screenshot)

### Defining the Deployment Process

- Define your Deployment Process is found within the project you just set up

(Screenshot)

- Click Define Your Deployment Process 
- Click Add Step and you should have the following screen

(Screenshot)

- Click the Script tile 

(Screenshot)

- Within the Run a Script Screen:

(Screenshot)

- Use the default name
- Leave the enabled box ticked
- Within Execution Location, Select run on the Octopus Server
- In Script Source, select Inline source code (with optional package references)
- Choose your language of choice to run Hello World e.g. PowerShell
- Add your Hello World Code for example in Bash: `echo "Hello, Ethan!"`

(Screenshot)

-Click Save

### Create and Deploy a Release.

Now that you have created a environment, project and added a Hello World Script. Now it's time to deploy.

- Within the screen above click Create Release

(Screenshot)

- This then creates the release and a version number is given.
- You can add release notes if you wish
- Click Save
- Click Deploy to Test (Or your project name)

(Screenshot)

- Leave everything default and click Deploy
- You've now successfully deployed. 
- You should see the following success screen

(Screenshot)

- Click logs to see that Hello, (Your name) has ran!



