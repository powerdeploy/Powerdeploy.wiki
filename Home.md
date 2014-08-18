Powerdeploy is a lightweight application deployment tool built on [PowerShell][] that is simple enough to get up and running right away but powerful enough to deploy just about any application.

Want to jump right in?  Try [getting started](Getting-Started).

## Guiding Principles ##

If you have a team of people who can script installs and manage deployments, or high-end deployment orchestration tools, you probably have everything you need to continuously deploy your applications.  On the other hand, continuous deployment doesn't require expensive tools or complicated infrastructure.  

Whether you're trying to auto deploy an application for the first time or round out your arsenal of deployment processes and tools, Powerdeploy can help because it's:

* Simple to start with: Powerdeploy, at its foundation, provides a very narrow and specific set of functionality that makes it easy to get started without weeding through manuals or wading through videos.
* Extensible to grow with: Powerdeploy provides extensions, and extensibility that can make even complicated application deployments easy.
* Independent of other infrastructure and tools: Powerdeploy does not depend on other deployment workflow tools or installation frameworks.  It can be used on its own, from your workstation to deploy an application on demand, or in collaboration with workflow, continuous integration, and continuous deployment tools to provide application deployments in situations where rigorous processes are followed.  

## Learn More ##
* [Getting started](Getting-Started)
* [Building a package](Building)
	* Package naming
	* Package layout
	* Commands, etc.
* [Deploying a package](Deploying)
	* [Install a package locally](Install-Package)
	* [Deploy a package remotely](Deploy-Package)
	* [Do installation stuff](Install-Application)
	* [Prepare a computer for remote deployment](Prepare-Remote)
* [Configuring an application](Configuring)
	*
	* Get-ConfigurationVariable
	* Resolve-ConfigurationVariable
	* Installation Cmdlets
		* Get-DeploymentVariable
	* Conventions
		* Testing conventions
	* Configuration
	* [Post Installation Script](Post-Install-Script)
* [Testing a package](Testing)
* Examples: bare metal website, bare metal service

Rolling directories, How to deploy different types of applications, ways to build the right package (especially console applications), admin rights

[[images/two-stage-overview.png]]

[PowerShell]: http://technet.microsoft.com/en-us/library/bb978526.aspx
