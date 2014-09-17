Most of the samples in Office 365 Developer Patterns and Practices are created against Office 365 MT. This means that they [reference the v16 assemblies](https://github.com/OfficeDev/PnP/tree/dev/Assemblies/16) located in PnP.

If you want to test these samples against SharePoint 2013 on-premises then you'll need to make some changes to the solution that you want to run. A first step will be setting the site URL of the SharePoint project to your on-premises developer site:

![](http://i.imgur.com/KTfsxLV.png)

This will result in an error: *Unknow SharePoint version*.

To fix this problem you'll first need to replace the referenced version 16 assemblies by their version 15 counterparts. Easiest is to delete them from the project and then add references to the [v15 assemblies that are part of PnP](https://github.com/OfficeDev/PnP/tree/dev/Assemblies/15).

![](http://i.imgur.com/HPwJf1O.png)

Once that's done there's a final step to take. Open the **properties page** for the SharePoint project, select the **"SharePoint" tab** and set the **Target SharePoint Version** to "SharePoint 2013" as shown below.

![](http://i.imgur.com/96QgXru.png)

Final result will be that the connection error is gone and your developer site moves to status Online:

![](http://i.imgur.com/Mdr98ex.png)


