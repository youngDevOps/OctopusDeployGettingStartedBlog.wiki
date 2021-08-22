# In this section, our aim to install and configure Octopus Deploy application on Windows

Once Configured, you will be able to start the deployment process.

## Configuring SQL Server express

### Initiate SQL Server Express

After opening SQL Server Express, you should see the following welcome screen: 

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/SQL+Server+Express/SQL+Server+intial+welcome+page.PNG)

### Add a new SQL server instance

To add a new SQL server instance you need to:

- Click add a New SQL Sever stand-alone installation or add features to an existing application 

The initial welcome screen will then show:

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/SQL+Server+Express/NEW+SQL+Server+set+up+screen.PNG)
(Add SQL Server Set up screen)

Within configuration, make the following changes within the sidebar:

- **Installation Type** - Perform a new installation of SQL Sever 2019
- **Instance Configuration** - Named Instance - octopusdeploy (You can name it whatever suits best)

## Configuring Octopus Deploy

To configure Octopus Deploy follow the following steps after loading up Octopus Manager

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Intial+configuration+page.PNG)

- Click Get Started 
- **License** - Input the licence key found within your Octopus Deploy Organisation Dashboard.

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Liscence+key+input.PNG)

- **Home** - Set Octopus Deploy its Home directory. I've kept it default.  

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+set+up+directory.PNG)

- **Service Account** - Add a Service account (local or custom domain), I'm using local.

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+Set+up+service+account.PNG)

- **Database** - Octopus Deploy will create a new SQL Server for you. Leave everything default if you've followed the above steps.
           - You can configure server name, authentication (Windows only if hosted on same machine) and database.

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+Database+set+up+screen.PNG)
          
- Add system account to Database

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+Database+Windows+Authentication+1+(Add+system+acccount).PNG)

- **Web Portal** - You can configure the HTTP listening port and virtual directory. 

https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+Web+portal+set+up+screen.PNG

- **Authentication** - Can be done via Username and password or windows authentication. I've used Username and Password

Username/Password Login

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+Authentication+UP.PNG)

Active Directory Login

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+Authentication+AD.PNG)

- **Install** - Click the install button

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+final+installation+screen.PNG)

- Installation finished screen.

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+Installation+Success+Screen.PNG)

- Click **Finish** 
- **Post Success Screen**

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Deploy+Set+up/Octopus+Deploy+Post+installation+screen.PNG)

## Octopus Deploy Web Portal

- Open in browser with browser http://localhost:80/

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Web+Portal/SQL+Server+intial+welcome+page.PNG)

- **Log in** with the credentials set earlier

![](https://s3.console.aws.amazon.com/s3/object/octopusdeployblogimages?region=eu-west-2&prefix=Octopus+Web+Portal/Login+page.PNG)

## Maintenance of Octopus Deploy Server 

- To **Start/Restart/Stop or Reinstall** Octopus Deploy Server. You can find it on the welcome screen of Octopus Manager

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Octopus+Maintenance+/Starting+Web+Page.PNG)

You are now logged in and have an operational Octopus Deploy web portal. 

Get ready to deploy in the next section!

          



