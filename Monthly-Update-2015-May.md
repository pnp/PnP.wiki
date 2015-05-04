The **Office 365 Developer Patterns and Practices** project was announced at the end of July 2014 and there has been tremendous interest for the project since, which we truly appreciate! We have received lots of valuable contributions from the community and input on the overall planning. This wiki page is collecting the highlights from the past month.

We will also cover the details of the latest release during our [May community call](https://github.com/OfficeDev/PnP/wiki/Community-call) on Tuesday May 12th. If you are interested on seeing some of the new samples in action and hear about the future then feel free to join that call.

If you have any questions, comments or feedback, please participate in our discussions in the [Office 365 Patterns and Practices Yammer group](http://aka.ms/OfficeDevPnPYammer) at [http://aka.ms/OfficeDevPnPYammer](http://aka.ms/OfficeDevPnPYammer). We already have close to 2400 members in this group with lively discussions on different app model related topics.

## Latest changes
### Provisioning Engine ###
The first version of the provisioning engine was released with the April release. For the May release the provisioning has been further improved and stabilized. Below list contains the main updates that have been added in the May release:
* Support for the [community driven provisioning schema](https://github.com/OfficeDev/PnP-Provisioning-Schema). Previous schema is still supported: you can load your model using the old schema and persist again using the 2015-05 schema version if you want to update your models
* Improved provider model to allow multiple versions of a formatter
* Support for adding pages
* Support for adding web parts to web part and wiki pages
* Support for site collection managed metadata 
* DataRow support to add rows during provisioning
* Support for lookup columns
* Support for taxonomy fields
* Support for setting properties on added files
* Progress delegate to monitor progress
* Fixes for on-premises usage 
* Lot's of performance enhancements
* Lot's of smaller enhancements and fixes

### PnP ###
* **[PnP Core](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core)**: Lots of re-factoring done to improve code quality and completeness:
    * Massive amount of **provisioning engine updates** (see above)
    * Usage of new **version 16.1 CSOM assemblies** delivered via the [SharePoint Online Client Side Object Model](https://www.nuget.org/packages/Microsoft.SharePointOnline.CSOM/) nuget package
    * Page **output cache configuration** support
    * Both **[PnP Core Nuget packages](https://www.nuget.org/packages?q=officedevpnp)** (cloud and on-premises) have been also updated accordingly.
* **New** sample **[Branding.InjectResponsiveCSS](https://github.com/OfficeDev/PnP/tree/master/Samples/Branding.InjectResponsiveCSS)** demonstrates how to update out of the box seattle.master user experience responsive without a need to modify the master page as such, but rather to take advantage of the AlternateCssUrl property in Web level
* **New** sample **[Core.ListRatingSettings](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.ListRatingSettings)** lets you enable Social features like Rating/Likes on publishing lists and libraries
* **New** sample **[Branding.JSLink](https://github.com/OfficeDev/PnP/tree/master/Samples/Branding.JSLink)** includes sample re-usable code which demonstrate how you can use the new Client Side Rendering techniques along with JSLink hooks to modify the rendering of List Forms and Views. Specifically functionality includes:
    * Rendering a single-select Taxonomy field as cascading drop-downs
    * Rendering two related lookup fields as cascading Drop-Downs (single-select) or checkboxes (multi-select)
    * Presenting a Google Maps interface for selecting points or areas on a map
    * Sample Colour Picker with formatted display, custom editing (as drop-downs) and a sample validators
* **New** sample **[BusinessApps.ChatRoom](https://github.com/OfficeDev/PnP/tree/master/Samples/BusinessApps.ChatRoom)** shows a method for creating a chat room within a SharePoint web part. The solution uses details from the user's profile to identify the sender of the message and uses SignalR to push messages out to each instance of the chat room. 
* **New** sample **[Provisioning.WorkflowTemplate](https://github.com/OfficeDev/PnP/tree/master/Samples/Provisioning.WorkflowTemplate)** shows how to provision workflow template (.wsp) in on-premises or in Office 365 Dedicated using CSOM. Solution gives you insight how to migrate reusable workflow across site collection and insight how to automate process of deploying and activating reusable workflow packages by investigating solution structure and SharePoint CSOM 
* **New** sample **[Excel.TableBindingFormatting](https://github.com/OfficeDev/PnP/tree/master/Samples/Excel.TableBindingFormatting)** demonstrates techniques for creating a table binding, adding rows to an existing binding, applying table styles and applying cell formatting in an Excel Add-in.
* **New** sample **[Outlook.UpsPackageTracker ](https://github.com/OfficeDev/PnP/tree/master/Samples/Outlook.UpsPackageTracker)** demonstrates how to create an Add-in for Outlook which extracts data from a mail message, retrieves data from an external service and formats the data for display
* Updated sample **[Core.Throttling](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.Throttling)** fixes a flaw where non handled web exceptions where not thrown causing the code to hang in certain cases 
* Updated sample **[ECM.DocumentSets](https://github.com/OfficeDev/PnP/tree/master/Samples/ECM.DocumentSets)** as this now also works for MT with the latest CSOM redistributable 
* Updated sample **[Core.Settings.LocaleAndLanguageWeb](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.Settings.Audit)** as this now also works for MT with the latest CSOM redistributable 
* Updated sample **[Core.Settings.Audit](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.Settings.LocaleAndLanguage)** as this now also works for MT with the latest CSOM redistributable 
* Updated component **[Core.TaxonomyPicker](https://github.com/OfficeDev/PnP/tree/master/Components/Core.TaxonomyPicker)** now contains the taxonomy picker features from the Core.TaxonomyPicker sample solution. To avoid further confusion the sample project has been removed. Furthermore several performance enhancements have been done + keyboard support has been extended
* Updated component **[Core.PeoplePicker](https://github.com/OfficeDev/PnP/tree/master/Components/Core.PeoplePicker)** documentation explains how you can include a placeholder attribute to the people picker. People picker now also properly handles quotes in user's names
* **New** solution **[Provisioning.Framework.Cloud.Async](https://github.com/OfficeDev/PnP/tree/master/Solutions/Provisioning.Framework.Cloud.Async)** shows how to build self-service site collection provisioning solution using the Office 365 Developer PnP provisioning engine.
* Updated solution **[PowerShell.Commands](https://github.com/OfficeDev/PnP/tree/master/Solutions/PowerShell.Commands)** with **additional commands and various other updates**. See the [changelog](https://github.com/OfficeDev/PnP/blob/master/Solutions/PowerShell.Commands/changelog.md) of the PowerShell solution for more details.
* Updated the **[v16 CSOM assemblies](https://github.com/OfficeDev/PnP/tree/master/Assemblies/16)** with the assemblies from the **version 16.1 CSOM assemblies** delivered via the [SharePoint Online Client Side Object Model](https://www.nuget.org/packages/Microsoft.SharePointOnline.CSOM/) nuget package 
* Updated the **[v15 CSOM assemblies](https://github.com/OfficeDev/PnP/tree/master/Assemblies/15)** with the April CU updates 
* Updated **[April community call](https://github.com/OfficeDev/PnP/tree/master/Documentation/Community%20Calls)** presentation with latest version


### PnP Guidance articles ###
The [PnP Guidance](https://github.com/OfficeDev/PnP-Guidance) repository has been setup for working on articles. Part of these articles are already available on [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx) and more will follow. Everyone can update these articles via updating them in github and the changes will flow back to [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx) once the synchronization setup has been completed.

There's already a significant amount of articles that has been added to the **[PnP MSDN node](http://aka.ms/OfficeDevPnPMSDN)** at http://aka.ms/OfficeDevPnPMSDN

In the this release the following new articles have been added:
* [Injecting JavaScript into SharePoint the safe way](https://github.com/OfficeDev/PnP-Guidance/blob/master/articles/Injecting%20JavaScript%20into%20SharePoint%20the%20safe%20way.md)
* [Query SharePoint change log with ChangeQuery and ChangeToken](https://github.com/OfficeDev/PnP-Guidance/blob/master/articles/Query-SharePoint-change-log-with-ChangeQuery-and-Change-Tokens.md)
* [Transform farm solutions to the SharePoint app model](https://github.com/OfficeDev/PnP-Guidance/blob/master/articles/Transform-farm-solutions-to-the-SharePoint-app-model.md)
* [App model recipe - Custom field type](https://github.com/OfficeDev/PnP-Guidance/blob/master/articles/app-model-recipe-custom-field-type.md)
* [App model recipe - Remote Timer Jobs](https://github.com/OfficeDev/PnP-Guidance/blob/master/articles/app-model-recipe-remote-timer-jobs.md)
* [App model recipe - Site Columns and Content Types](https://github.com/OfficeDev/PnP-Guidance/blob/master/articles/app-model-recipe-site-columns-and-content-types.md)
* [App model recipe - Site Provisioning](https://github.com/OfficeDev/PnP-Guidance/blob/master/articles/app-model-recipe-site-provisioning.md)
* [App model recipe - Themes](https://github.com/OfficeDev/PnP-Guidance/blob/master/articles/app-model-recipe-themes.md)

## Key contributors for the May 2015 release
Here’s the list of most activate contributors (in alphabetical order) during the month April. We are looking forward to continue working with such a talent and hope to get more additional people involved on this joint effort to help the community in the transition towards Office 365 and SharePoint app model techniques.

**Thank you for your assistance and contributions from the behalf of the community. You are making a difference!**

* Akhilesh Nirapure (Rapid Circle) - [@AkhileshN](https://twitter.com/AkhileshN)
* Camilo Borges - [@camiloborges](https://twitter.com/camiloborges)
* Eric Skaggs (http://www.catapultsystems.com) - [@skaggej](https://twitter.com/skaggej)
* Erwin van Hunen (Knowit AB) - [@erwinvanhunen](https://twitter.com/erwinvanhunen)
* Heather Solomon (SharePoint Experts, Inc) - [@speheather](https://twitter.com/speheather)
* Ilker Karimanov
* Ivan Vagunin (Knowit AB) - [@ivagunin](https://twitter.com/ivagunin)
* Ken Domen (Nike.com) - [@kendomen](https://twitter.com/kendomen)
* Marat Bakirov - [@mbakirov](https://twitter.com/mbakirov)
* Martin Hatch (https://www.martinhatch.com) - [@MartinHatch](https://twitter.com/MartinHatch)
* Nanddeep Nachan - [@NanddeepNachan](https://twitter.com/NanddeepNachan)
* Paolo Pialorsi (PiaSys.com) - [@PaoloPia](https://twitter/paolopia) 
* Patrik Björklund (Alloc IT) - [@pbjorklund](https://twitter.com/pbjorklund)
* Paul Schaeflein - [@paulschaeflein](https://twitter.com/paulschaeflein)
* Radi Atanassov (OneBit Software) - [@RadiAtanassov](https://twitter.com/RadiAtanassov)
* Ronald Booden (www.booden.net)
* Sly Gryphon (Readify) - [@sgryphon](https://twitter.com/sgryphon)
* Stefan Bauer (n8d) - [@StfBauer](https://twitter.com/StfBauer)
* Todd Baginski (Canviz LLC) - [@toddbaginski](https://twitter.com/toddbaginski)
* Torsten Schuster (http://sutor.ws) - [@tsc_sutor](https://twitter.com/tsc_sutor)
* Vincent Verbeek (Point 42) - [@vverbeek87](https://twitter.com/vverbeek87)
* Vladimir (OneBit Software)

Here’s the list of Microsoft people who have been closely involved on the PnP work during last month.

* Antons Mislevics (Microsoft)
* Bert Jansen (Microsoft) - [@O365Bert](https://twitter.com/O365Bert)
* Brian Michely (Microsoft) - [@brianmichely](https://twitter.com/brianmichely)
* Dan Budimir (Microsoft)
* Doug Perkes  (Microsoft) - [@dougperkes](https://twitter.com/dougperkes)
* Frank Chen (Microsoft)
* Frank Marasco (Microsoft) - [@frank_marasco](https://twitter.com/frank_marasco)
* Jeremy Thake (Microsoft) - [@jthake](https://twitter.com/jthake)
* Jonathan Huss (Microsoft) - [@JonathanHuss](https://twitter.com/JonathanHuss)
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

![](http://i.imgur.com/cCEPUPv.png)

### Traffic

![](http://i.imgur.com/oFV4aHU.png)

### Punch Card

![](http://i.imgur.com/eQGCEeo.png)

See [About Repository Graphs](https://help.github.com/articles/about-repository-graphs/) for more details on above statistics.
