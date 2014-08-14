Powerdeploy is a lightweight application deployment tool built on [PowerShell][].

The ...

Principles:

* Simple to start with: Powerdeploy, at its foundation, provides a very narrow and specific set of functionality that makes it easy to get started without weeding through manuals or wading through videos.
* Basic core
* Extensible
* Robust
* Independent of other infrastructure and tools: Powerdeploy does not depend on other deployment workflow tools or installation frameworks.  Powerdeploy can be used on its own, from your workstation to deploy an application on demand, or in collaboration with workflow, continuous integration, and continuous deployment tools to provide Windows application deployments with more rigorous process.  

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

![Overview](images/two-stage-overview.png)

## Syntax highlighting


You can also highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://www.pygments.org/


Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/


Have fun!

[PowerShell]: http://technet.microsoft.com/en-us/library/bb978526.aspx