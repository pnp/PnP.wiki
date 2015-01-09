Office 365 Developer Patterns and Practices project was announced on end of July 2014 and there has been tremendous interest for the project since, which has been great. We have received lot of valuable contributions from community and input on the overall planning. This wiki page is collecting the highlights from past month.

We will also Cover the details on the latest release during our [January community call](https://github.com/OfficeDev/PnP/wiki/Community-call) on Tuesday 13th of January. If you are interested on seeing some of the new samples live and hear about the future, join on that call.

If you have any questions, comments or feedback, please join the latest discussions from the [Office 365 Patterns and Practices Yammer group](http://aka.ms/OfficeDevPnPYammer) at [http://aka.ms/OfficeDevPnPYammer](http://aka.ms/OfficeDevPnPYammer). We already have almost 1500 members in this group with lively discussion on different app model practices.

Both [PnP Core Nuget packages](https://www.nuget.org/packages?q=officedevpnp) (cloud and on-premises) have been also updated accordingly.

## Latest changes
* **[PnP Core](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core)**: Lots of re-factoring done to improve code quality and completeness:
    * Deprecated methods are moved to separate cs files to improve the code readability
    * Unit tests are adjusted to run against SharePoint on-premises (v15)
    * Unit tests are adjusted to run using app only token 
    * Tenant extensions have been revised to only allow CreateSite and DeleteSite for on-premises
    * Bug fixing and refactoring of the UploadFile method
    * Taxonomy field creation now works with an entity class (TaxonomyFieldCreationInformation)
    * Permission setting by role definition name
    * ContentType retrieval extensions now can optionally use the `AvailableContentTypes` instead of the default `ContentTypes`
    * Support to deploy master pages and page layouts in a folder structure in the master page gallery
    * Clone extension method for ClientContext instances
* New sample **[Core.OnPrem.S2S.WindowsCertStore](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.OnPrem.S2S.WindowsCertStore)** shows how a high-trust SharePoint app can use a certificate that has been stored in the Windows Certificate Store on the Windows Server that is hosting the web application
* New sample **[Core.DisplayCalendarEvents](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.DisplayCalendarEvents)** that shows how to use REST API to retrieve calendar events and process them in order to display them using a third party component which has features SharePoint does not such as tooltip information on when hovering over an event, or multiple calendar overlays with custom styling based on event properties, etc
* New sample **[Core.Settings.LocaleAndLanguage](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.Settings.LocaleAndLanguage)** which demonstrates how to control regional and language settings in SharePoint site level using CSOM
* New sample **[Core.Settings.Audit](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.Settings.Audit)** that demonstrates how to control auditing settings in the site collection level using CSOM
* New sample **[Debug.Tracing](https://github.com/OfficeDev/PnP/tree/master/Samples/Debug.Tracing)** that shows how to use tracing and error logging in SharePoint provider hosted apps
* New sample **[OfficeGraph.Demo.App](https://github.com/OfficeDev/PnP/tree/master/Samples/OfficeGraph.Demo.App)** showing how to consume the Office Graph API to return the collegues with whom you most closely work with
* New solution **[Core.ConnectedSigRAngularJSAppParts](https://github.com/OfficeDev/PnP/tree/master/Solutions/Core.ConnectedSigRAngularJSAppParts)** based on AngularJS that enables a master detail pattern using different app parts that are connected via SignalR
* New solution **[OD4B.Configuration.Async](https://github.com/OfficeDev/PnP/tree/master/Solutions/OD4B.Configuration.Async)** that shows how to asynchronously handle OneDrive for Business customization
* New solution **[Governance.SiteUsageReport](https://github.com/OfficeDev/PnP/tree/master/Solutions/Governance.SiteUsageReport)** which is a console application designed to run periodically as a scheduled task. It will get data for all site collections in a tenant and send an email with key statistics like used storage quota, the last content modification date, the count of the webs.
* New **[Guidance](https://github.com/OfficeDev/PnP/tree/master/Guidance)** folder which will contain PnP articles and guidance. Currently following articles are included:
    * How to handle OneDrive for Business customization
    * How to configure SharePoint Provider-Hosted Apps for distribution
    * How to configure Office 365 API Projects for distribution
* New **[Content Pack](https://github.com/OfficeDev/PnP/blob/master/Documentation/SharePoint2013andSharePointOnlineSolutionPacks.zip)** that now contains Enterprise Content Management solutions and guidance
* Updated CSOM [**Assemblies/15/Microsoft.SharePoint.Client.dll**](https://github.com/OfficeDev/PnP/tree/master/Assemblies) library to December 2014 CU version
* Added **[December community call](https://github.com/OfficeDev/PnP/tree/master/Documentation/Community%20Calls)** presentation

## Key contributors for the January 2015 release
Here’s the list of most activate contributors (in alphabetical order) during the month December. We are looking forward to continue working with such a talent and hope to get more additional people involved on this joint effort to help the community in the transition towards Office 365 and SharePoint app model techniques.

**Thank you for your assistance and contributions from the behalf of the community. You are making a difference!**
* Andrew Connell - [@andrewconnell](https://twitter.com/andrewconnell)
* Erwin Van Hunen (Knowit AB) - [@erwinvanhunen](https://twitter.com/erwinvanhunen)
* Marc Grabow
* Mark Wilson - [@PlanetWilson](https://twitter.com/PlanetWilson)
* Nanddeep Nachan
* Radi Atanassov (OneBit Software) - [@RadiAtanassov](https://twitter.com/RadiAtanassov)
* Stijn Neirinckx
* Vardhaman Deshpande (Content and Code) - [@vrdmn](https://twitter.com/vrdmn)


Here’s the list of Microsoft people who have been closely involved on the PnP work during last month.

* Bert Jansen (Microsoft) - [@O365Bert](https://twitter.com/O365Bert)
* Brian Michely (Microsoft) - [@brianmichely](https://twitter.com/brianmichely)
* Frank Marasco (Microsoft) - [@frank_marasco](https://twitter.com/frank_marasco)
* Jeremy Thake (Microsoft) - [@jthake](https://twitter.com/jthake)
* Matt Mazzola (Microsoft) - [@mdmb54](https://twitter.com/mdmb54)
* Richard diZerega (Microsoft) - [@richdizz](https://twitter.com/richdizz)
* Ricky Kirkham (Microsoft)
* Suman Chakrabarti (Microsoft) - [@sumanch](https://twitter.com/sumanch)
* Steve Walker (Microsoft) - [@sharepointing](https://twitter.com/sharepointing)
* Vesa Juvonen (Microsoft) - [@vesajuvonen](https://twitter.com/vesajuvonen)

# Latest statistics
Here's some statistics from the PnP repository. It's great to see for example how our punch card looks like, since it proofs that this is truly a global effort with contributions 24/7.

### Contributions

![](http://i.imgur.com/TTp0lA5.png)

### Traffic

![](http://i.imgur.com/Bco4WtZ.png)
(Traffic is lower due to holiday period)

### Punch Card

![](http://i.imgur.com/NeBCzOG.png)
