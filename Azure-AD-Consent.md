If you're an AAD Admin, you can handle the next bit yourself. If not, you'll need to go get one. Even though it says in the portal that it doesn't need admin consent, it does. It's a change that for whatever reason isn't in the portal UI yet. 

You'll need to construct a URL like this one:
`https://login.microsoftonline.com/<YOUR TENANT ID>/oauth2/authorize?client_id=<YOUR APPLICATION/CLIENT ID>&response_type=code&redirect_uri=<RETURN URI>&response_mode=query&resource=https%3A%2F%2Fgraph.windows.net%2F&state=12345&prompt=admin_consent`

There are some specific pieces to call out:
- `Tenant ID` - this is your Azure AD tenant ID. This should be in appsettings.json for your app. There are other ways to find it readily available on the internet.
- `Application\Client ID` - this is your app's ID in Azure AD - which should be in your app's config as well as in the portal
- `Return URL` - this is largely irrelevant, as we really don't need to actually sign-in to the app - but it *does* need to be listed in the reply URLs of your AAD application.
- `prompt=admin-consent` - this one is the kicker. This will force an administrator to consent to the requested application's permissions **for the entire organization** as opposed to just him or herself. This is an important distinction.

## Consent UX
Each different user type will see different things if consent isn't performed during login:
### Normal User
![](https://raw.githubusercontent.com/jpda/azure-ad-netcore-sample/master/docs/images/3-consent-user.png)

Note the user can't even consent - meaning a user won't even be able to login in this state.

### Admin without prompt=admin_consent
![](https://raw.githubusercontent.com/jpda/azure-ad-netcore-sample/master/docs/images/4-consent-admin.png)

Note the verbiage - the admin is consenting to allow the application to use his/her info only.

### Admin with prompt=admin_consent
![](https://raw.githubusercontent.com/jpda/azure-ad-netcore-sample/master/docs/images/5-consent-admin-org.png)

The difference here is clear that this is organization-wide.