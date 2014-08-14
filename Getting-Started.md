It's easy to get rolling with Powerdeploy.  This tutorial will get you from build to a working deployment in a few minutes.

>This tutorial assumes that you have installed the Powerdeploy PowerShell module.  If you haven't, [install it now](Install-Powerdeploy-Module).

# Find something to deploy #
You'll obviously need something to deploy for Powerdeploy to be useful to you.  Any application can be deployed, but some common ones are:

 * Windows services
 * Web applications
 * Console applications

The tutorial uses the xxxxxx application in the examples folder included with the Powerdeploy module (you'll need to remember where you installed it).  You can also use your own application if you'd like, just make sure you adjust the steps as necessary.


(requirements: powerdeploy module installed, application created)

# Create the package structure #

Powerdeploy expects your files to be [structured a certain way](Deployment-Package) within the deployment package.  Let's set up a simple structure that we can use to create a package.

__Create a staging folder for the files to be packaged__

```
md c:\temp\package
```

__Add a content folder (this is where your application will go)__

```
md c:\temp\package\content
```

__Add the application content__

```
cp c:\temp\modules\powerdeploy\examples\xxxxx c:\temp\package\content
```

# Create the deployment package #

Before you can can use Powerdeploy to create a package, you'll need to make sure that the module is loaded.

```
Import-Module powerdeploy
```

Once the module is loaded, [New-DeploymentPackage](New-DeploymentPackage-Cmdlet) can take care of the details of turning your staging folder into a package.

```
New-DeploymentPackage c:\temp\package ConsoleApplication 1.2.3 c:\temp
```

You should now have a new file called `PD_ConsoleApplication_1.2.3.zip` in `c:\temp`.

# Install the package #

Although you'll often want to take advantage of Powerdeploy's [two-stage deployment](Deploy-Package), you can always install an application locally as well, using [Install-DeploymentPackage](Install-DeploymentPackage-Cmdlet).  This is also a great way to test a deployment.

```
# Install our application, configured for the UAT environment
Install-DeploymentPackage c:\temp\PD_ConsoleApplication_1.2.3.zip -Environment UAT -TargetPath c:\temp\consoleapp
```

>It may seem odd that we need to supply the environment to install the application, but sometimes you'll have installation scripts within your package that will need to know which environment is being targeted.

__That's it!__

You should now have a new folder `c:\temp\consoleapp`...



* Add initialization script
* Prepare remote
* Deploy remote
