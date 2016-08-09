
The **Office 365 Developer and SharePoint Patterns & Practices** (PnP) initiative was announced at the end of July 2014 and has been great tool for Microsoft to engage with the community and vice versa. PnP initiative is a community driven program driven by the community for the community. PnP guidance has concentrated heavily on the SharePoint development models, but we are looking to share guidance around Microsoft Graph, Office client add-ins and other capabilities in the Office 365 platform. All contributions on these areas are more than welcome.

We will also cover the details of the latest release during our August 2016 [monthly community call](http://aka.ms/OfficeDevPnPCall) on Tuesday August 9th. If you are interested on seeing some of the new samples in action and hear about the future of this program, then feel free to join that call. You can download monthly recurring invite from http://aka.ms/OfficeDevPnPCall. 

### August 2016 monthly community call ###
Agenda for the Tuesday 9th of August [community call](http://aka.ms/OfficeDevPnPCall) at 8 AM PDT / 5 PM CET:

-  Summary on the August release and other program updates - [Vesa Juvonen](https://twitter.com/vesajuvonen) ~20-25 min 
-  Demo on Latest changes in [PnP Provisioning Engine](https://github.com/OfficeDev/PnP-Sites-core) - Paolo Pialorsi (Piasys.com) ~10-15 min
-  Demo on [ASP.net Core SP Token handling](http://dev.office.com/patterns-and-practices-detail/10979) - Radi Atanassov (OneBit Software) ~10-15 min
-  Demo on [PnP JavaScript Core component](https://github.com/OfficeDev/PnP-JS-core) latest updates and progress - Patrick Rodgers ~10-15 min

If you have any questions, comments or feedback, please participate in our discussions in the [Office 365 Patterns and Practices Yammer group](http://aka.ms/OfficeDevPnPYammer) at [http://aka.ms/OfficeDevPnPYammer](http://aka.ms/OfficeDevPnPYammer) or in the new [Office Network](https://network.office.com/) under [SharePoint developer group](https://network.office.com/t5/SharePoint-Developer/bd-p/SharePointDev). Notice that since Yammer Office 365 network will be shut down on 1st of September, would recommend moving the questions and discussions to Office 365 Network, so that we can continue the lively discussion around the PnP initiative as well.  

### PnP Office Hours and Special Interest Group (SIG) for JavaScript development ###
We started bi-weekly PnP Office Hours during February 2016 for addressing questions on how to contribute towards PnP. These are open discussions around what the Core team is doing and where the community members can assist. This time is also open for discussions around design decisions, challenges and possible issues in the PnP deliverables. You can download invite for the bi-weekly meeting from following location. Recording of these Office Hours are shared in the [PnP Yammer group](http://aka.ms/OfficeDevPnPYammer) and later in YouTube channel (created soon) within 24 hours after the recording was done. 

- http://aka.ms/OfficeDevPnPOfficeHours

Notice. Next Office Hours will be on Wednesday 10th of August - If you have questions for example around the code-behind sandbox solution support in the SharePoint Online, please join this call.

Special Interest Groups (PnP SIGs) concept was created to ensure that you can more easily get involved in the PnP initiative for the specific topic. We piloted this more with JavaScript SIG, which has been quite popular and has produced already new JavaScript Core component for the JavaScript development. 

- Yammer group – http://aka.ms/OfficeDevPnPYammerSPClient
- Gitter - https://gitter.im/OfficeDev/PnP-JS-Core
- Invite to weekly call - http://aka.ms/OfficeDevPnPSPClientSIGCall

We are looking into possibility to start other SIGs during autumn 2016 for specific topics. 

### PnP Weekly Webcasts since last release ###
We started new PnP Weekly Webcast on October 2015 and have continued releasing new videos since that.  All web casts will be to the [PnP Channel 9 section](http://aka.ms/OfficeDevPnPVideos). Here's the new web casts released after the last monthly release.

- 6th of June - [Introduction to Microsoft Graph .NET SDK](http://dev.office.com/blogs/introduction-to-microsoft-graph-net-sdk)
- 13th of June - [Introducing SharePoint WebHooks](http://dev.office.com/blogs/introducing-sharepoint-webhooks)
- 20th of June - [Converting existing JavaScript apps to SharePoint Framework](http://dev.office.com/blogs/converting-existing-js-apps-to-sharepoint-framework)
- 8th of August - [Integrating Angular 1.x to SharePoint Framework Client Side web part](http://dev.office.com/blogs/integrating-angular-to-sharepoint-framework-client-side-web-part)

We are looking into moving the videos to YouTube during autumn 2016, so that they are more easily consumable. 

## PnP repositories in GitHub
There are quite a few different GitHub repositories under the PnP brand since we wanted to ensure that you can easily find and reuse what's relevant for you. We do also combine multiple solutions to one repository, so that you can more easily sync and get latest changes of our released guidance and samples. 

In general, we do recommend you to use the [PnP sample search tool](http://dev.office.com/patterns-and-practices-resources) at dev.office.com for locating relevant material for you. This should be easier and faster than trying to locate relevant material from GitHub. 

Here's the current repository structure, including short description for each of them. 

* [PnP](https://github.com/OfficeDev/PnP) - Main repository for SP add-in, Office 365, Unified API etc. samples
* [PnP-Guidance](https://github.com/OfficeDev/PnP-Guidance) - Guidance, presentations and articles sync'd to MSDN
* [PnP-Sites-Core](https://github.com/OfficeDev/PnP-Sites-Core) - Office Dev PnP Core component 
* [PnP-PowerShell](https://github.com/OfficeDev/PnP-PowerShell) - Office Dev PnP PowerShell Cmdlets
* [PnP-JS-Core](https://github.com/OfficeDev/PnP-JS-Core) - Office Dev PnP Core component for JavaScript
* [PnP-Tools](https://github.com/OfficeDev/PnP-Tools) - Tools and scripts for SharePoint and Office 365
* [PnP-Office-Addins](https://github.com/OfficeDev/PnP-OfficeAddins) - Office Add-in samples and models (starting)
* [PnP-Partner-Pack](https://github.com/OfficeDev/PnP-Partner-Pack) - Packaged guidance with detailed instructions on setting things up in Office 365 and in Azure.
* [PnP-Transformation](https://github.com/OfficeDev/PnP-Transformation) - Material specifically for the transformation process. Currently includes samples around InfoPath replacement. Some tools coming also soon.
* [PnP-OfficeAddins](https://github.com/OfficeDev/PnP-OfficeAddins) - Samples for the Office Add-ins development
* [PnP-Provisioning-Schema](https://github.com/OfficeDev/PnP-provisioning-schema) - PnP Provisioning engine schema repository

Note. We are looking again to do some level of refactoring of the PnP repositories due the upcoming model for the new SharePoint Framework. Changes will be introduced later during 2016 when SharePoint vNext development models are being released.

## Latest changes
### Provisioning Engine ###
The first version of the [PnP remote provisioning engine](http://channel9.msdn.com/blogs/OfficeDevPnP/Introduction-to-PnP-site-remote-provisioning-engine) was released with the May 2015 release. For the August 2016 release we have continued to add new supported capabilities and made significant improvements from stability perspective for both SharePoint Online and SharePoint on-premises (2013 and 2016). This list contains the main updates that have been added in the August 2016 release:

* General overall quality and performance improvements for on-premises and online
* Support for the [2016-05 provisioning schema](https://github.com/OfficeDev/PnP-Provisioning-Schema/blob/master/ProvisioningSchema-2016-05.md) added
	* Navigation element support - structural and managed metadata driven navigation
	* ForceCheckout setting support for list level
	* Support to break role inheritance for sub sites (copy permission options)
	* Support for Contributors and Managers for TermGroups
	* BaseSiteTemplate support
	* Support for user custom actions in list level
	* SUpport for reused and deprecated terms
* Support for ITemplateProviderExtensions, which can be used to execute custom code before or after template extraction and saving
* Remove custom action support for web and site collection level
* Search setting handling for both web and site collection level
* Support removing default content type from lists and libraries
* Added support for Directories in template handling to connectors
* Updates on OpenXML handling around the pnp file type handling
* Updates on workflow provisioning handling
* Updates on web part handling in home page extraction logic  
* Calculate field handling fixes when field is located in root web or when referenced as site columns
* Significant unit/integration test improvements
* Updated base templates for the SPO, 2013 and 2016 - used in delta handling

See also https://testautomation.sharepointpnp.com/ for day-to-day results and executed tests. 

### PnP JavaScript Core Component ###
 
### PnP sample library ###
Here's updates cross the PnP code sample library by the community on the code and documentation, which is great way to contribute as well. 

* **[PnP Core](https://github.com/OfficeDev/PnP-sites-Core)**: Lots of re-factoring done to improve code quality and completeness:
    * **provisioning engine updates** (see above)
    * Improvements in workflow extension methods
    * General bug fixing, performance and quality improvements
    * Updated to use latest CSOM version for SharePoint Online
    * Automated documentation updated to [md file](https://github.com/OfficeDev/PnP-Sites-Core/blob/master/Core/Documentation.md)
    * Removal of deprecated methods (methods are 2 releases in the code after deprecation)
    * Build and test automation improvements with unit test changes
    * All **[PnP Core Nuget packages](https://www.nuget.org/packages?q=officedevpnp)** (cloud and on-premises) updated with new version
* **[PnP JavaScript Core](https://github.com/OfficeDev/PnP-JS-Core)**: Version 1.0.3 finalized:
    * Official v1.0.3 version released as npm package
* **New** sample **[SharePoint.RESTAPI](http://dev.office.com/patterns-and-practices-detail/11073)** which illustrates how to play with the Microsoft SharePoint REST API from PowerShell or from SharePoint add-in.
* **New** sample **[MicrosoftGraph.Office365.DotNetSDK](http://dev.office.com/patterns-and-practices-detail/11072)** which illustrates how to use the Microsoft Graph API SDK for .NET from console application and asp.net MVC application.
* **New** sample **[Outlook.ConsumeGraphAPI](http://dev.office.com/patterns-and-practices-detail/11074)** his is a sample Outlook Add-in - built using Microsoft Visual Studio 2015 - that consumes the Microsoft Graph API via REST/AJAX, using ADAL.JS and the current user's context in Office 365.
* Updated sample **[SharePoint.PnP-JS-Core](http://dev.office.com/patterns-and-practices-detail/10978)** with set of interactive demos for using the [PnP JavaScript Core Library](https://github.com/OfficeDev/PnP-JS-Core). Implemented as a SharePoint hosted add-in, so that you can easily try them out and see live results
* Updated **[MicrosoftGraph.Office365.Generic](http://dev.office.com/patterns-and-practices-detail/7225)** sample with additional demos on using Microsoft Graph around Office 365
* Updated sample **[BusinessApps.O365ProjectsApp](http://dev.office.com/patterns-and-practices-detail/10980)** which contains code samples for upcoming book "Programming Office 365" for Microsoft Press. In particular it contains samples for: Office 365 Applications, Remote Timer Job and Graph SDK
* Updated **[Core.TaxonomyPicker](http://dev.office.com/patterns-and-practices-detail/1893)** component with small styling fixes and improved handling of the dom structure updates
* Updated solution **[Provisioning.VSTools](http://dev.office.com/patterns-and-practices-detail/10950)** to support VS2015, including numerous improvements
* Updated solution **[Tenant Information Panel](http://dev.office.com/patterns-and-practices-detail/7266)** with additional fixes and capabilities
* Script to get inventory of all SharePoint sandbox solutions from Office 365 / SharePoint Online - [SharePoint.Sandbox.ListSolutionsFromTenant](https://github.com/OfficeDev/PnP-Tools/tree/master/Scripts/SharePoint.Sandbox.ListSolutionsFromTenant)
* Updated **[PnP-PowerShell Commands](https://github.com/OfficeDev/PnP-PowerShell)** with new CommandLets and with few fixes
	* Overall quality improvements and bug fixes
	* Allow inclusion of .pnp files to template packages
	* New CmdLets Get-SPORequestAccessEmails and Set-SPORequestAccessEmails for controlling request access emails on sites
	* New CmdLet Convert-SPOFolderToProvisioningTemplate for creating pnp template files from folder 
	* Updated Apply-ProvisioningTemplete and Get-Provisioning template to support template provider extensions (custom code executed when extracting template)
	* Updated Connect-SPOnline to support forms based authentication (on-premises)
	* Updated Get-ProvisioningTemplate CmdLet to support setting display name and image preview
	* Get-ProvisioningTemplated updated to support extraction of term group security (managers and contributors)
	* Updated Set-SPOWeb to have description, master oage URL and custom master page URL properties
	* Updated New-SPOProvisioningTemplateFromFolder for better asset file handling
	* Added support for latest CSOM 
	* Updates on the test cases
	* Updated help details for CmdLets 
	* Updated [documentation](https://github.com/OfficeDev/PnP-PowerShell/blob/master/Documentation/readme.md) for CmdLets
* Updates to the [PnP Partner Pack](https://github.com/OfficeDev/PnP-Partner-Pack)
	* Small adjustments around the implementation for upcoming v2.0 release with open source template gallery
	* Updated to use the latest Nuget package for SharePoint Online

![PnP Super Man](https://camo.githubusercontent.com/9235336fc8d2fc4c86c599ab2ea266fc0bb3439e/687474703a2f2f692e696d6775722e636f6d2f354c33344d4e6b2e706e67)

### PnP Guidance articles ###

The [PnP Guidance](https://github.com/OfficeDev/PnP-Guidance) repository contains guidance articles which are published at [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx). Starting from end of May 2016 this process was changed to be fully automated and there's automatic contributors list in the MSDN side showing who have been providing updates to these documents. We are looking forward on your contributions around real life learnings in different areas. Read more details around this open publishing model from following blog post

* [Contributing to Office Dev PnP and SharePoint PnP documentation just got easier](http://dev.office.com/blogs/contributing-to-office-dev-pnp-and-sharepoint-pnp-documentation-just-got-easier)

Here's new guidance articles since the last release communications

* [Sandbox solution transformation guidance](https://msdn.microsoft.com/en-us/pnp_articles/sandbox-solution-transformation-guidance)

See MSDN articles from the **[PnP MSDN section](http://aka.ms/OfficeDevPnPMSDN)** at http://aka.ms/OfficeDevPnPMSDN


### PnP Guidance videos ###
You can find all PnP videos from our Channel 9 section at http://aka.ms/OfficeDevPnPVideos. This location contains already significant amount of detailed training material, demo videos and community call recordings. Since last release communications, we have released one additional guidance video:

* [PnP Provisioning Engine - Introducing PnP file type for template handling](https://channel9.msdn.com/blogs/OfficeDevPnP/PnP-Provisioning-Engine-Introducing-PnP-file-type-for-template-handling)

## Key contributors for the August 2016 release
Here’s the list of active contributors (in alphabetical order) during past month in PnP repositories. PnP is really about building tooling together with the community for the community, so your contributions are highly valued cross the Office 365 customers, partners and obviously also at Microsoft. 

**Thank you for your assistance and contributions from the behalf of the community. You are making a difference!**

* Andreas Hebeisen - [andreashebeisen](https://github.com/andreashebeisen)
* Chuck Cassel - [casselc](https://github.com/casselc)
* Chau (Joe) Nguyen - [chauey](https://github.com/chauey)
* Eric Scott Owens (Computer Enterprises Inc.) - [eric-scott-owens](https://github.com/eric-scott-owens)
* Erwin van Hunen (Rencore) - [@erwinvanhunen](https://twitter.com/erwinvanhunen) 
* Daniel Laskewitz (Sogeti) - [@laskewitz](https://twitter.com/laskewitz)
* Danny Engelman (365CSI.com) - [@Danny_Engelman](https://twitter.com/Danny_Engelman)
* DevArvindsa alias - [DevArvindsa](https://github.com/DevArvindsa)
* Dragan Panjkov - [@panjkov](https://twitter.com/panjkov)
* Elio Struyf - [@eliostruyf](https://twitter.com/eliostruyf)
* Gautam Sheth (Rapid Circle) - [gautamdsheth](https://github.com/gautamdsheth)
* Ivan Vagunin (Knowit Oy) - [@ivagunin](https://twitter.com/ivagunin) 
* johnnygoodey GitHub alias - [johnnygoodey](https://github.com/johnnygoodey)
* jornh GitHub alias - [jornh](https://github.com/jornh)
* kenglover GitHub alias - [kenglover](https://github.com/kenglover)
* Massimo Prota (Rapid Circle) - [@massimoprota](https://twitter.com/massimoprota)
* Matt Carter (Business Cloud Integration Ltd) - [m-carter1](https://github.com/m-carter1)
* Mauricio nunes - [mauricionr](https://github.com/mauricionr)
* Michael Schau (WorkPoint A/S) - [@SchauDK](https://twitter.com/SchauDK)
* Michael Toole (Perficient, Inc.) - [miket9884](https://github.com/miket9884)
* Mikael Svenson (Puzzlepart) - [@mikaelsvenson](https://twitter.com/mikaelsvenson)
* Paolo Pialorsi (PiaSys.com) - [@PaoloPia](https://twitter.com/PaoloPia) 
* Pieter Veenstra (Bluesource) - [@PieterVeenstra](https://twitter.com/PieterVeenstra) 
* Radi Atanassov (OneBit Software) - [@RadiAtanassov](https://twitter.com/RadiAtanassov) 
* Sergei Sergeev - [s-KaiNet](https://github.com/s-KaiNet)
* Shantha Kumar T - [sksnips](https://github.com/sksnips)
* Staffan Nelemans - [StaffanNelemans](https://github.com/StaffanNelemans)
* Stephan Steiger (IOZ AG) - [@robi26](https://github.com/robi26)
* v-raredd GitHub alias
* Waldek Mastykarz (Rencore) - [@waldekm](https://twitter.com/waldekm)

**Companies**
Here's the companies, which provided support for PnP initiative for this month by allowing their employees working for the benefit of others in the PnP initiative. There were also people who contributed from other companies during last month, but we did not get their logos and approval to show them on time for this communications. If you still want your logo for this month's release, please let us know and share the logo with us. Thx.

<table style="border:0px;text-align:center;">
<tr>
<td><img src="http://i.imgur.com/pRerRgg.jpg" /></td>
<td><img src="http://i.imgur.com/yOcIbUk.jpg" /></td>
<td><img src="http://i.imgur.com/iiwFaRj.png" /></td>
</tr>
<tr>
<td><img src="http://i.imgur.com/cE93f1d.png" /></td>
<td><img src="http://i.imgur.com/TV2HgO5.png "/></td>
<td><img src="http://i.imgur.com/MM3ZahM.png" /></td>
</tr>
<tr>
<td><img src="http://i.imgur.com/ZygNqHb.png" /></td>
<td><img src="http://i.imgur.com/b1IpOMd.jpg" /></td>
<td><img src="http://i.imgur.com/MxPERgW.png" /></td>
</tr>
</table>

**Microsoft people**
Here’s the list of Microsoft people who have been closely involved on the PnP work during last month.

* Alex Randall (Microsoft) - [@alex_randall_](https://twitter.com/alex_randall_)
* Antons Mislevics (Microsoft) - [GitHub](https://github.com/antonsmislevics)
* Bert Jansen (Microsoft) - [@O365Bert](https://twitter.com/O365Bert)
* Brian Michely (Microsoft) - [@brianmichely](https://twitter.com/brianmichely)
* Dan Budimir (Microsoft) - [MSDN blog](http://blogs.msdn.com/b/boodablog)
* David Rei (Microsoft) - [MSDN blog](http://blogs.msdn.com/davidrei)
* Frank Marasco (Microsoft) - [@frank_marasco](https://twitter.com/frank_marasco)
* Karine Bosch (Microsoft) - [@kboske](https://twitter.com/kboske)
* Kiki Shuxteau (Microsoft)
* Koen Zomers (Microsoft) - [@koenzomers](https://twitter.com/koenzomers)
* Laura Graham (Microsoft) - [Lauragra](https://github.com/Lauragra)
* Mike Morrison (Microsoft) - [mike-morrison](https://github.com/mike-morrison)
* Neil Hodgkinson (Microsoft) - [GitHub](https://github.com/nellymo)
* Patrick Rodgers (Microsoft) - [GitHub](https://github.com/patrick-rodgers)
* Rob Howard (Microsoft) - [robmhoward](https://github.com/robmhoward)
* Roy Harper (Microsoft) - [roharp](https://github.com/roharp)
* Vesa Juvonen (Microsoft) - [@vesajuvonen](https://twitter.com/vesajuvonen)

# Latest statistics
Here's traffic statistics from the [PnP](https://github.com/OfficeDev/PnP), [PnP PowerShell](https://github.com/OfficeDev/PnP-PowerShell), [PnP Sites Core (.NET)](https://github.com/OfficeDev/PnP-Sites-Core) and [JavaScript Core component](https://github.com/OfficeDev/PnP-JS-Core) repository. 

### Traffic at PnP repository

![](http://i.imgur.com/DvPSfQQ.png)

### Traffic at PnP Sites Core (.NET) repository

![](http://i.imgur.com/GHvLB7i.png)

### Traffic at PnP PowerShell repository

![](http://i.imgur.com/8BnQKCM.png)

### Traffic at PnP JS Core repository

![](http://i.imgur.com/e4NML8O.png)

See [About Repository Graphs](https://help.github.com/articles/about-repository-graphs/) for more details on above statistics.

# Next steps #
* August 2016 monthly community call is on 9th of August at 8 AM PDT / 5 PM CET for latest release details with demos - Download invite with detailed schedule for your time zone from http://aka.ms/OfficeDevPnPCall. 

![](http://i.imgur.com/B4kyR1W.png)


----------
