Most of the samples in Office 365 Developer Patterns and Practices are created against Office 365 MT. This means that they [reference the v16 assemblies](https://www.nuget.org/packages/Microsoft.SharePointOnline.CSOM).

If you want to test these samples against SharePoint 2013 on-premises then you'll need to make some changes to the solution that you want to run. A first step will be setting the site URL of the SharePoint project to your on-premises developer site:

![](http://i.imgur.com/KTfsxLV.png)

This will result in an error: *Unknow SharePoint version*.

To fix this problem you'll first need to replace the referenced version 16 assemblies by their version 15 counterparts (or SP2016 versions). Easiest is to delete them from the project and then add references to the [v15 assemblies that are part of PnP](https://github.com/OfficeDev/PnP-Sites-Core/tree/master/Assemblies/15).

![](http://i.imgur.com/HPwJf1O.png)

Once that's done there's a final step to take. Open the **properties page** for the SharePoint project, select the **"SharePoint" tab** and set the **Target SharePoint Version** to "SharePoint 2013" as shown below.

![](http://i.imgur.com/96QgXru.png)

Final result will be that the connection error is gone and your developer site moves to status Online:

![](http://i.imgur.com/Mdr98ex.png)

## What about SharePointOnlineCredentials class in on-premises? ##
Some of the samples make use of the SharePointOnlineCredentials class to create a valid clientcontext object. This class however does not work in SharePoint on-premises and as such you need to revert to another approach which essentially comes down to providing a NetworkCredential class as is shown below.

```C#
ClientContext clientContext = new ClientContext(siteUrl); 
clientContext.Credentials = new System.Net.NetworkCredential(user, password, domain);
```

If you're using the PnP core library via either NuGet of via the code that you've pulled down you can also make use of the [AuthenticationManager](https://github.com/OfficeDev/PnP-Sites-Core/blob/master/Core/OfficeDevPnP.Core/AuthenticationManager.cs) class that has the following methods to create a valid clientcontext:

```C#
public ClientContext GetSharePointOnlineAuthenticatedContextTenant(string siteUrl, string tenantUser, string tenantUserPassword)
public ClientContext GetAppOnlyAuthenticatedContext(string siteUrl, string realm, string appId, string appSecret)
public ClientContext GetNetworkCredentialAuthenticatedContext(string siteUrl, string user, string password, string domain)
public ClientContext GetADFSUserNameMixedAuthenticatedContext(string siteUrl, string user, string password, string domain, string sts, string idpId)
```

From above list GetAppOnlyAuthenticatedContext, GetNetworkCredentialAuthenticatedContext and [GetADFSUserNameMixedAuthenticatedContext](https://github.com/OfficeDev/PnP-Sites-Core/blob/master/Core/SAML%20authentication.md) work perfectly fine against on-premises.
