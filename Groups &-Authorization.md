In the on-premises, Windows AD + Kerberos world, we've had it pretty easy - we can use the `Authorize[Role="AD Group"]` tag and quickly control access by group membership. Unfortunately, it required a load of infrastructure - DCs, KDCs, workstations, etc - and limited user choice and experience, as our app + device landscape becomes considerably more diverse. 

In Azure AD, we have to play it a bit differently. We can (in order of long-term sustainability + maintainability):
- Use [Azure AD Application Roles
] (https://blogs.technet.microsoft.com/enterprisemobility/2014/12/18/azure-active-directory-now-with-group-claims-and-application-roles/)
- Use the raw group claims to make authorization decisions
- Resolve the group claim names via the AAD or Microsoft Graph and keep our code the same

Let's talk about the pros/cons here - clearly, for new development, you want to give Azure AD Application Roles a look. Here we're separating AD group membership from application role, which is a good thing - this keeps things flexible and since groups can be assigned to AAD App Roles, you can still get the same experience without a whole lot of extra effort (but keep in mind - group assignment requires Azure AD Premium).

In other cases, especially if you're heavily invested in group management + membership (especially with a lot of integration points, push/pull from ERP, CRM, business systems, etc), perhaps groups are the best way forward. 

Azure AD groups, as emitted in the tokens, *will only be the AAD GUIDs of the groups*. This is fine if you know them ahead of time or want to integrate them into your code. In some cases, however, this can be a bit of a mess - if you use different directories for dev/test/production, or perhaps you want your code to be quickly reusable on-prem targeting Windows AD.

To enable group claims in your tokens, open the AAD Application manifest in the Azure portal and add 'All' or 'SecurityGroups' to the `groupMembershipClaims` property of your manifest. Save it - at this point, you'll have a new set of claims delivered in tokens during sign-in.

![](https://raw.githubusercontent.com/jpda/azure-ad-netcore-sample/master/docs/images/1-manifest.png)

## Dealing with group claims
Group claims are received as the AAD GUID with claim type 'groups' - you can access them on the claimset however you would usually and make authorization decisions that way...but since we have this nice Authorize framework in MVC, wouldn't it be nice to reuse it?

Without any additional or special permissions, you can add the group claims in as Role claims during sign-in. This way, you can use the authorization framework without any extra effort.

In the [code] (https://github.com/jpda/azure-ad-netcore-sample/blob/master/src/azure-ad-netcore-sample/Startup.cs), you'll see a simple way of adding them all in a single statement:

```
extraIdentity.AddClaims(groups.Select(x => new Claim(ClaimTypes.Role, x.Value)));
```

At this point, our Role claims are part of the user identity and when the cookie is written, those group GUIDs will be available for use just like we used group names on-prem previously - for example, group claim `f7e568a7-c9c0-4945-be34-7ac5ce183bed`, we can use 
```
[Authorize(Role="f7e568a7-c9c0-4945-be34-7ac5ce183bed")]
```
on a method/controller to make authorization decisions - pretty straightforward.

None of this requires any additional permission within AAD, so you can do this right now without involving an Azure AD Administrator. 

If you need to [resolve group names] (), read on.

# Resolving Group Names
In some cases, group names may be required - either because of an existing process or portability between platforms. Regardless, we can do this pretty easily - instead of adding the group GUID to the roles claims, we can resolve the name of the group via the Graph API and put the group name in the roles claims.

Be aware, however, that this will involve a new system, the Azure AD Graph or the Microsoft Graph, and as such we'll now need to request and use additional security tokens for calling those APIs. In nearly every case, we'll also need an Azure AD Administrator to consent to this before we can actually request tokens on behalf of a user, or app-only tokens to act as the application. < add consent link >