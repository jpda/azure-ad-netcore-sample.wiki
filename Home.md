Welcome to the azure-ad-netcore-sample wiki!

Notes on configuration + deployment, plus more info than you probably wanted on why some things are the way they are.

# Azure Configuration
- Create a new [Azure AD Application registration] (https://portal.azure.com/#blade/Microsoft_AAD_IAM/ApplicationsListBlade)
- Update [appsettings.json] (https://github.com/jpda/azure-ad-netcore-sample/blob/master/src/azure-ad-netcore-sample/appsettings.json) with your app's Client ID, Tenant ID and Tenant name
- (optional) Add your own custom claims in the `OnTokenValidated` event in `Startup.cs::Configure`

For authentication, you can stop here. At this point, your app is using Azure AD for user sign-in - although we're only authenticating the user. Authorization decisions are all up to you + your app at this point.

[Click here to dive into groups + memberhsip] (https://github.com/jpda/azure-ad-netcore-sample/wiki/Groups%C2%A0&-Authorization)