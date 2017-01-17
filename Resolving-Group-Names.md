In some cases, group names may be required - either because of an existing process or portability between platforms. Regardless, we can do this pretty easily - instead of adding the group GUID to the roles claims, we can resolve the name of the group via the Graph API and put the group name in the roles claims.

**Be aware**, however, that this will involve a new system, the Azure AD Graph or the Microsoft Graph, and as such we'll now need to **request and use additional security tokens for calling those APIs.** In nearly every case, we'll also need an Azure AD Administrator to consent to this before we can actually request tokens on behalf of a user, or app-only tokens to act as the application.

## Application Permissions
You'll need to add the permissions you need to your Azure AD app. Back in the portal...

- Find your application + head to 'Required Permissions'
- The Azure AD Graph is likely already listed - choose it, or add it if it is not
- You can also elect to use the [Microsoft Graph] (https://graph.microsoft.io) as it's the newest endpoint and should be the main one going forward. If you go that route, you'll need to update a few pieces of the code accordingly (e.g., from graph.windows.net to graph.microsoft.com, as well as the request path). I'll update this over time to use the Microsoft graph instead of AAD's graph.
- For our purposes, we only need two delegated permissions:
```
Sign in and read user profiles
Access the directory as the signed-in user
```
![](https://raw.githubusercontent.com/jpda/azure-ad-netcore-sample/master/docs/images/2-permissions.png)

At this point, save that up and we're done with the app, but we'll need to get consent handled before progressing to querying the graph.

Head over to [consent] (https://github.com/jpda/azure-ad-netcore-sample/wiki/Azure-AD-Consent) to get that all sorted before moving on.

## Querying the graph
Once consent has been granted, resolving group names is a simple graph API call to resolve the GUID to a group name:

- Request authorization code during initial sign-in
- Consume code + swap for an access token
- Call graph with access token
- Add resolved group name to claimset of type Role
