To deploy this service you will need a Microsoft Azure account with an active subscription.

There are two ways to deploy this service:

- Visual Studio
- GitHub

# Visual Studio
Clone this repo and open up the solution in Visual Studio (version >= 15.3 and Visual Studio 2017 Tools for Azure Functions installed).

Right click the project "AzContactForm.ResourceGroup" and click "Deploy".

Select your subscription and resource group and click the "Deploy" button.

# GitHub
On the repository page click on the folder "AzContactForm.ResourceGroup".

Click the button "Deploy to Azure".

This will send you to deploy.azure.com where you'll be presented with a screen to setup and deploy the resource to your subscription.

...

The deployment process should take a few minutes. When it completes head over to your Azure Portal to view the deployed resources.

You will find three resources of types:

- App Service Plan
- App Service
- Storage account