The **Office 365 Developer Patterns and Practices** project was announced at the end of July 2014 and there has been tremendous interest for the project since, which we truly appreciate! We have received lots of valuable contributions from the community and input on the overall planning. This wiki page is collecting the highlights from the past month.

We will also cover the details of the latest release during our [March community call](https://github.com/OfficeDev/PnP/wiki/Community-call) on Tuesday March 10th. If you are interested on seeing some of the new samples in action and hear about the future then feel free to join that call.

If you have any questions, comments or feedback, please participate in our discussions in the [Office 365 Patterns and Practices Yammer group](http://aka.ms/OfficeDevPnPYammer) at [http://aka.ms/OfficeDevPnPYammer](http://aka.ms/OfficeDevPnPYammer). We already have close to 2000 members in this group with lively discussions on different app model related topics.

# Important! #
This package contains v1.0 version of PnP core component which is cleaned from obsolete methods.


## Latest changes
### PnP ###
* **[PnP Core](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core)**: Lots of re-factoring done to improve code quality and completeness:
    * Throttling support added across PnP Core library via the `ExecuteQueryRetry` extension method
    * All non SharePoint specific extensions are marked as obsolete and will be dropped when we go to v1.0 during the March 2015 update
    * Cleanup of usings, comments, ...
    * List permission setting support added
    * Use `XDocument` instead of `XmlDocument`
    * Improved taxonomy import and export routines
    * Language agnostic retrieval of page library
    * Added `CredentialManager` utility class
    * Custom actions extensions can now also be used on the `Site` object (next to the `Web` object)
    * Both **[PnP Core Nuget packages](https://www.nuget.org/packages?q=officedevpnp)** (cloud and on-premises) have been also updated accordingly.
* **New** sample **[Core.UserProfiles.Sync](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.UserProfiles.Sync)** shows how to push user profile properties from Azure AD to the SharePoint user profile store
* **New** sample **[Core.ODataBatch](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.ODataBatch)** shows how to perform batching of REST requests
* **New** sample **[Core.WebPartOnAppWebPage](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.WebPartOnAppWebPage)** shows how to provision a web part to a app web page by using a module
* **New** sample **[Provisioning.Hybrid.Simple](https://github.com/OfficeDev/PnP/tree/master/Samples/Provisioning.Hybrid.Simple)** demonstrates the simplest possible hybrid setup with Azure storage queues, WebJobs and Service Bus relay
* Updated sample **[Office365Api.Overview](https://github.com/OfficeDev/PnP/tree/master/Samples/Office365Api.Overview)** has been completely revamped: it now uses the Office 365 RTM API and a brand new MVC sample application has been added
* Updated sample **[Core.JavaScriptCustomization](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.JavaScriptInjection)** now properly deals with Minimal Download Strategy (MDS)
* Updated sample **[OD4B.NavLinksInjection](https://github.com/OfficeDev/PnP/tree/master/Samples/OD4B.NavLinksInjection)** now properly deals with Minimal Download Strategy (MDS) and does not show duplicate navigation bars anymore
* Updated sample **[AzureAD.GroupMembership](https://github.com/OfficeDev/PnP/tree/master/Samples/AzureAD.GroupMembership)** now uses Graph API 2.0 and shows some additional scenarios like getting all 
* Updated sample **[Provisioning.SubSiteCreationApp](https://github.com/OfficeDev/PnP/tree/master/Samples/Provisioning.SubSiteCreationApp)** now does applies a custom theme and logo as part of the sub site provisioning
* Updated sample **[Branding.ApplyBranding](https://github.com/OfficeDev/PnP/tree/master/Samples/Branding.ApplyBranding)** now supports activation and deactivation of branding
* Updated component **[Core.TaxonomyPicker](https://github.com/OfficeDev/PnP/tree/master/Components/Core.TaxonomyPicker)** has improved CSS
* **New** solution **[Governance.ContentTypeEnforceRetention](https://github.com/OfficeDev/PnP/tree/master/Solutions/Governance.ContentTypeEnforceRetention)** shows a console application designed to run periodically as a scheduled task or Azure WebJob. It will crawl all items in given site collections and find old items by last modified date on which you then can perform an action (e.g. archive old items, start a workflow,...)
* **New** solution **[Governance.SiteUsageReport](https://github.com/OfficeDev/PnP/tree/master/Solutions/Governance.SiteUsageReport)** is a background task that gets data for all site collections in a tenant and sends an email with key statistics like used storage quota, the last content modification date, the count of the webs
* Updated solution **[PowerShell.Commands](https://github.com/OfficeDev/PnP/tree/master/Solutions/PowerShell.Commands)**with additional commands and various other updates. See the [changelog](https://github.com/OfficeDev/PnP/blob/master/Solutions/PowerShell.Commands/changelog.md) of the PowerShell solution for more details
* **New** **[Content Pack](https://github.com/OfficeDev/PnP/blob/master/Documentation/SharePoint2013andSharePointOnlineSolutionPacks.zip)** that now contains localization and user profile solutions and guidance
* Updated the **[FTC reference solution](https://github.com/OfficeDev/PnP/tree/master/Reference%20Material)** by adding a module that deploys a document to the Contoso library
* Added **[February community call](https://github.com/OfficeDev/PnP/tree/master/Documentation/Community%20Calls)** presentation


### PnP Guidance articles ###
A new [PnP Guidance](https://github.com/OfficeDev/PnP-Guidance) repository has been setup for working on articles. Part of these articles are already available on [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx) and more will follow. Everyone can update these articles via updating them in github and the changes will flow back to [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx) once the synchronization setup has been completed.

There has been significant amount of new articles added to PnP MSDN node at http://aka.ms/OfficeDevPnPMSDN

The following articles have been moved over from the PnP guidance:
 * How to handle OneDrive for Business customization
 * How to configure SharePoint Provider-Hosted Apps for distribution
 * How to configure Office 365 API Projects for distribution

Following articles have been added:
 * **New**: How to deploy Office 365 API samples to Microsoft Azure
 * **New**: Overview of the new capabilities added per CSOM release
 * **New**: The guidance of the ECM content pack has been created as articles
 * **New**: Getting Started with azure WebJobs ("timer jobs") for your Office 365 Sites

## Key contributors for the February 2015 release
Here’s the list of most activate contributors (in alphabetical order) during the month December. We are looking forward to continue working with such a talent and hope to get more additional people involved on this joint effort to help the community in the transition towards Office 365 and SharePoint app model techniques.

**Thank you for your assistance and contributions from the behalf of the community. You are making a difference!**
* Andrew Connell - [@andrewconnell](https://twitter.com/andrewconnell)
* Eric Skaggs (http://www.catapultsystems.com) - [@skaggej](https://twitter.com/skaggej)
* Erwin van Hunen (Knowit AB) - [@erwinvanhunen](https://twitter.com/erwinvanhunen)
* Gavin Barron - [@gavinbarron](https://twitter.com/gavinbarron)
* Nanddeep Nachan - [@NanddeepNachan](https://twitter.com/NanddeepNachan)
* Paolo Pialorsi (PiaSys.com) - [@PaoloPia](https://twitter/paolopia) 
* Patrik Björklund (Alloc IT) - [@pbjorklund](https://twitter.com/pbjorklund)
* Robert Skyttberg (@NetRelations) - [@robertskyttberg](https://twitter.com/robertskyttberg)
* Radi Atanassov (OneBit Software) - [@RadiAtanassov](https://twitter.com/RadiAtanassov)
* Tobias Zimmergren (Tozit AB) - [@zimmergren](http://twitter.com/zimmergren)
* Torsten Schuster 
* Vardhaman Deshpande (Content and Code) - [@vrdmn](https://twitter.com/vrdmn)

Here’s the list of Microsoft people who have been closely involved on the PnP work during last month.

* Antons Mislevics (Microsoft)
* Bert Jansen (Microsoft) - [@O365Bert](https://twitter.com/O365Bert)
* Brian Michely (Microsoft) - [@brianmichely](https://twitter.com/brianmichely)
* Dan Budimir (Microsoft)
* Frank Chen (Microsoft)
* Frank Marasco (Microsoft) - [@frank_marasco](https://twitter.com/frank_marasco)
* Jeremy Thake (Microsoft) - [@jthake](https://twitter.com/jthake)
* Kiki Shuxteau (Microsoft)
* Laura Graham (Microsoft)
* Reeza Ali (Microsoft)
* Ricky Kirkham (Microsoft)
* Ron Tielke (Microsoft)
* Sami Nieminen (Microsoft)
* Steve Walker (Microsoft) - [@sharepointing](https://twitter.com/sharepointing)
* Vesa Juvonen (Microsoft) - [@vesajuvonen](https://twitter.com/vesajuvonen)

# Latest statistics
Here's some statistics from the PnP repository. It's great to see for example how our punch card looks like, since it proofs that this is truly a global effort with contributions 24/7.

### Contributions

[pic]

### Traffic

[pic]

### Punch Card

[pic]

See [About Repository Graphs](https://help.github.com/articles/about-repository-graphs/) for more details on above statistics.
