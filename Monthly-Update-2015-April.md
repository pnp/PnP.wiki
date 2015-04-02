The **Office 365 Developer Patterns and Practices** project was announced at the end of July 2014 and there has been tremendous interest for the project since, which we truly appreciate! We have received lots of valuable contributions from the community and input on the overall planning. This wiki page is collecting the highlights from the past month.

We will also cover the details of the latest release during our [April community call](https://github.com/OfficeDev/PnP/wiki/Community-call) on Tuesday April 14th. If you are interested on seeing some of the new samples in action and hear about the future then feel free to join that call.

If you have any questions, comments or feedback, please participate in our discussions in the [Office 365 Patterns and Practices Yammer group](http://aka.ms/OfficeDevPnPYammer) at [http://aka.ms/OfficeDevPnPYammer](http://aka.ms/OfficeDevPnPYammer). We already have close to 2200 members in this group with lively discussions on different app model related topics.


## Latest changes
### Provisioning Engine ###
**The PnP site provisioning framework is released as v1.0**. This provisioning framework is designed to provision site collections and sites with standardized XML schema. In the v1.0 release we are releasing few example schema's, but are also working on aligning this schema fully with the [PnP Provisioning Schema](https://github.com/OfficeDev/PnP-Provisioning-Schema) effort. V1.0 release could be considered as a community preview version and we are looking for getting feedback and comments on the provided engine. We will also continue working and updating this engine in daily basis in our [dev branch](https://github.com/OfficeDev/PnP/tree/dev).

In v1.0 the engine supports provisioning of new sites based on predefined xml. We are working on finalizing the xml creation based on existing sites. This means that xml files, or actually `ProvisioningTemplate` objects, can be extracted from any existing site. These `ProvisioningTemplate` objects can be used as a template and can be applied to newly created sites. This enables excellent business user driven scenarios for configuring the used templates in the customer tenants. 

The PnP Site provisioning framework is based on domain model thinking where the actual engine is implemented using objects, which can be created dynamically using code or they can be created based on xml using our xml providers. The framework also provides an open architecture that allows to design additional providers if you want to serialize site provisioning objects to some other format. Actual site assets, like logo or theme files are connected to the model using Connectors. As part of this version we released connectors for file system, SharePoint and Azure Blob Storage. This means that you can associate any of thee connectors for your provisioning based on the location where you want to retrieve/store your assets (e.g. pulling down the branding assets from an Azure blob store).

The engine can be easily hooked up to console application, provider hosted apps, WebJobs, PowerShell or any other managed code just by adding reference to PnP Core component (link). Notice that [PnP PowerShell](https://github.com/OfficeDev/PnP/tree/master/Solutions/PowerShell.Commands) has been updated with new commands which supports usage of the provisioning engine in your custom PowerShell scripts. 

We will provide significant amount of additional samples and documentation in upcoming days and weeks on how the engine can be used as part of your deployments. 

### PnP ###
* **[PnP Core](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core)**: Lots of re-factoring done to improve code quality and completeness:
    * **[Provisioning engine](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core/OfficeDevPnP.Core/Framework/Provisioning)** is part of the PnP Core.
    * Remove content types from list support.
    * Both **[PnP Core Nuget packages](https://www.nuget.org/packages?q=officedevpnp)** (cloud and on-premises) have been also updated accordingly.
* **New** sample **[Core.MMSNavigationSample](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.MMSNavigationSample)** demonstrates how to you can create MMS Based navigation for a site collection
* **New** sample **[ECM.DocumentSets](https://github.com/OfficeDev/PnP/tree/master/Samples/ECM.DocumentSets)** demonstrates how to use the new documentset CSOM API.
* **New** sample **[Core.ListItemChangeMonitor](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.ListItemChangeMonitor)** shows how to apply the ChangeQuery object to monitor list item changes.
* **New** scenario **[Provisioning.Framework.Console](https://github.com/OfficeDev/PnP/tree/master/Scenarios/Provisioning.Framework.Console)** demonstrates the basic usage of the PnP provisioning engine.
* **New** solution **[Core.CDNManager](https://github.com/OfficeDev/PnP/tree/master/Solutions/Core.CDNManager)**. The CDN Manager is used to manage Content Delivery Network (CDN) references for JavaScript Libraries and Cascading Style Sheets (CSS) in SharePoint 2013 sites. Using the CDN Manager prevents multiple references to the same library and conflicts between libraries that may arise when such references are not managed globally.
* Updated solution **[PowerShell.Commands](https://github.com/OfficeDev/PnP/tree/master/Solutions/PowerShell.Commands)** with **additional commands and various other updates**. See the [changelog](https://github.com/OfficeDev/PnP/blob/master/Solutions/PowerShell.Commands/changelog.md) of the PowerShell solution for more details. Next to that the **individual commands now have documentation in the [MD format](https://github.com/OfficeDev/PnP/tree/master/Solutions/PowerShell.Commands/Documentation)**.
* Updated the **[v15 CSOM assemblies](https://github.com/OfficeDev/PnP/tree/master/Assemblies/15)** with the March CU updates 
* Updated **[March community call](https://github.com/OfficeDev/PnP/tree/master/Documentation/Community%20Calls)** presentation with latest version


### PnP Guidance articles ###
A new [PnP Guidance](https://github.com/OfficeDev/PnP-Guidance) repository has been setup for working on articles. Part of these articles are already available on [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx) and more will follow. Everyone can update these articles via updating them in github and the changes will flow back to [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx) once the synchronization setup has been completed.

There's already a significant amount of articles that has been added to the **PnP MSDN node** at http://aka.ms/OfficeDevPnPMSDN


## Key contributors for the April 2015 release
Here’s the list of most activate contributors (in alphabetical order) during the month February. We are looking forward to continue working with such a talent and hope to get more additional people involved on this joint effort to help the community in the transition towards Office 365 and SharePoint app model techniques.

**Thank you for your assistance and contributions from the behalf of the community. You are making a difference!**

* Ashish Trivedi (Readify) 
* David Mann (mannsoftware.com) - [@MannD](https://twitter.com/MannD)
* Erwin van Hunen (Knowit AB) - [@erwinvanhunen](https://twitter.com/erwinvanhunen)
* Henrik Gustafsson (Happy Solutions AB) - [@SharePointHenke](https://twitter.com/SharePointHenke)
* Hugh Wood (Rencore AB) - [@HughAJWood](https://twitter.com/HughAJWood)
* Marc Anderson (sympmarc.com) - [@sympmarc](https://twitter.com/sympmarc)
* Paolo Pialorsi (PiaSys.com) - [@PaoloPia](https://twitter/paolopia) 
* Radi Atanassov (OneBit Software) - [@RadiAtanassov](https://twitter.com/RadiAtanassov)
* Scot Hillier (shillier.com) - [@ScotHillier](https://twitter.com/ScotHillier)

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

![](http://i.imgur.com/TN4oX1t.png)

### Traffic

![](http://i.imgur.com/9XkxORO.png)

### Punch Card

![](http://i.imgur.com/xsPg0Y9.png)

See [About Repository Graphs](https://help.github.com/articles/about-repository-graphs/) for more details on above statistics.
