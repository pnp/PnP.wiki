
The **Office 365 Developer Patterns and Practices** (PnP) program was announced at the end of July 2014 and has been great tool for Microsoft to engage with the community and vice versa. PnP program is community driven program driven by the community for the community. PnP guidance has concentrated heavily on the SharePoint development models, but we are looking to extend the guidance more towards MIcrosoft Graph, Office client add-ins and how you can take advantage in general capabilities in the Office 365 platform. All contributions on this area are more than welcome.

We will also cover the details of the latest release during our January 2016 monthly community call on Tuesday January 12th. If you are interested on seeing some of the new samples in action and hear about the future fo this program, then feel free to join that call. You can download monthly recurring invite from http://aka.ms/OfficeDevPnPCall. 

### January 2016 monthly community call ###
Agenda for the Tuesday 12th of January [community call](http://aka.ms/OfficeDevPnPCall):

-  Summary on the January release and other updates in program - [Vesa Juvonen](https://twitter.com/vesajuvonen) ~15-20 min 
-  Demo on the [Business.Helpdesk](https://github.com/OfficeDev/PnP/tree/master/Solutions/BusinessApps.HelpDesk/BusinessApps.HelpDesk) solution - [Jonathan Huss](https://twitter.com/JonathanHuss) ~10-15 min
-  Demo on the Engine updates - [Erwin van Hunen](https://twitter.com/erwinvanhunen) ~10-15 min
-  3rd community demo - confirmation pending ~10-15 min

If you have any questions, comments or feedback, please participate in our discussions in the [Office 365 Patterns and Practices Yammer group](http://aka.ms/OfficeDevPnPYammer) at [http://aka.ms/OfficeDevPnPYammer](http://aka.ms/OfficeDevPnPYammer). We already have more than 3600 members in this group with lively discussions on different SharePoint and Office 365 development related topics. This is the most active developer group in the Office 365 Technical network and we are definitely proud and thankful of this. 

### PnP Weekly Web Casts during last month ###
We started new PnP Weekly Web Cast on October 2015 and have continued releasing new video web casts for each week.  All web casts will be to the [PnP Channel 9 section](http://aka.ms/OfficeDevPnPVideos). Here's the new web casts released after the last monthly release.

- 7th of Dec - [Office Dev PnP Web Cast – JavaScript performance considerations with SharePoint](http://dev.office.com/blogs/javascript-performance-considerations-with-sharepoint)
- 14th of Dec - [Office Dev PnP Web Cast – Provisioning engine and reference solution with AngularJS](http://dev.office.com/blogs/provisioning-engine-and-reference-solution-with-angularjs)
- 21st of Dec - [Office Dev PnP Web Cast – SharePoint Nuget Packages and PnP Core component](http://dev.office.com/blogs/sharepoint-nuget-packages-and-pnp-core-component)
- 4th of Jan - [Office Dev PnP Web Cast – Azure AD for Office 365 developer](http://dev.office.com/blogs/azure-ad-for-office-365-developer)

## PnP repo's in GitHub
There are quite a few different GitHub repositories under the PnP brand since we wanted to ensure that you can easily find and reuse what's relevant for you. We do also combine multiple solutions to one repository, so that you can more easily sync and get latest chanages of our released guidance and samples. 

In general we do recommend you to use the [PnP sample search tool](http://dev.office.com/patterns-and-practices-resources) at dev.office.com for locating relevant material for you. This should be easier and faster than trying to locate relevant material from GitHub. 

Here's the current repository structure, including short description for each of them. 

* [PnP](https://github.com/OfficeDev/PnP) - Main repository for SP add-in, Office 365, Unified API etc. samples
* [PnP-Guidance](https://github.com/OfficeDev/PnP-Guidance) - Guidance, presentations and articles which are partly sync'd to MSDN
* [PnP-Sites-Core](https://github.com/OfficeDev/PnP-Sites-Core) - Office Dev PnP Core component 
* [PnP-PowerShell](https://github.com/OfficeDev/PnP-PowerShell) - Office Dev PnP PowerShell Cmdlets
* [PnP-Tools](https://github.com/OfficeDev/PnP-Tools) - New repository for tools and scripts targeted more for IT Pro's and for on-premises for SP2013 and SP2016
* [PnP-Office-Addins](https://github.com/OfficeDev/PnP-OfficeAddins) - Office Add-in samples and models (starting)
* [PnP-Partner-Pack](https://github.com/OfficeDev/PnP-Partner-Pack) - Packaged guidance with detailed instructions on setting things up in Office 365 and in Azure.
* [PnP-Transformation](https://github.com/OfficeDev/PnP-Transformation) - Material specifically for the transformation process. Currently includes samples around InfoPath replacement. Some tools coming also soon.

## Latest changes
### Provisioning Engine ###
The first version of the [PnP remote provisioning engine](http://channel9.msdn.com/blogs/OfficeDevPnP/Introduction-to-PnP-site-remote-provisioning-engine) was released with the April 2015 release. For the January 2016 release we have continued to add new supported capabilities and made improvements from stability perspective for both Office 365 and on-premises. This list contains the main updates that have been added in the January release:

* Overall quality and performance improvements
* Selectable object handlers - you can chose which of the elements are processed using code or PowerShell
* Support for new [201512 schema](https://github.com/OfficeDev/PnP-Provisioning-Schema/blob/master/ProvisioningSchema-2015-12.md) 
* WebSettings section for site level settings like ReqeustAccessEmail, NoCrawl, WelcomePage, SiteLogo, MasterPage, CustomMasterPage. Some were previously under the composed look, but relocated here.
* Folders in libraries and in lists
* Security for files, folders, items and pages
* Home page extraction
* Composed Look updates with new logic
* Localization design implemented in schema - engine implementation coming in february release
* Support for custom token definitions via providers

Notice that engine does have backward compatibility, so all template files created with the old schema are still fully supported and if you re-serialized old schema file, it will be automatically transformed to use the latest schema version.
 
### PnP sample library ###
We have done general cleaning in the repository related on Nuget package updates and also removed some samples, which are no longer releavant. We are planning to continue these cleaning activities during the next months as well to streamline the repository and to combine some samples for reducing the overall number of similar samples and ot make more room for Graph and Office 365 API related content. Currently repository is still heavily bias for the SharePoint related samples. 

There's also significant amount of general updates on the existing samples done by the community on the code and documentation, which is great way to contribute as well. 

* **[PnP Core](https://github.com/OfficeDev/PnP-sites-Core)**: Lots of re-factoring done to improve code quality and completeness:
    * Version increased to 2.0 and assemblies are signed for easier consumption
    * **provisioning engine updates** (see above)
    * Support for web browser based login to Office 365
    * Improvements to ADFS based login for on-premises
    * General bug fixing and quality improvements
    * Removal of deprecated methods
    * Build and test automation improvements
    * Nuget package for SPO has also dependency on AppForSharePointOnlineWebToolkit to get SharePointContext and TokenHelper automatically
    * Both **[PnP Core Nuget packages](https://www.nuget.org/packages?q=officedevpnp)** (cloud and on-premises) have been also updated accordingly.
* **New** solution **[BusinessApps.HelpDesk](https://github.com/OfficeDev/PnP/tree/master/Solutions/BusinessApps.HelpDesk/BusinessApps.HelpDesk)** demonstrates combining various Office 365 and Azure resources into a single application that can be consumed simultaneously. The application includes functionality and data from Azure Active Directory, Microsoft Graph, SQL Azure, Yammer, and SharePoint Online.
* **New** sample **[UserProfile.BatchUpdate.API](https://github.com/OfficeDev/PnP/tree/master/Samples/UserProfile.BatchUpdate.API)** demonstrates usage of new User Profile Batch Update API. This capability is designed to handle mass updates cross multiple user profiles in the SharePoint Online. API makes it faster and more efficient to synchronize custom attributes from miscellanious systems to user profile properties.
* **New** sample **[Office.TypeScriptAddin](https://github.com/OfficeDev/PnP-OfficeAddins/tree/master/Samples/Office.TypeScriptAddin)** demonstrates extending the Visual Studio 2015 template for an Office task pane add-in with TypeScript and TypeScript type definitions.
* **Updated** sample **[Core.JavaScript](https://github.com/OfficeDev/PnP/tree/dev/Samples/Core.JavaScript)** is a consolidated set of JavaScript examples for use in your SharePoint/Patterns and Practices projects.
* Updated **[PnP-PowerShell Commands](https://github.com/OfficeDev/PnP-PowerShell)** with new CommandLets and with few fixes
	* Overall quality improvements
	* PowerShell Cmdlets are signed for easier consumption
	* Support for web browser based login to Office 365
	* Updated [documentation](https://github.com/OfficeDev/PnP-PowerShell/blob/master/Documentation/readme.md) for CmdLets
* Updates to the [PnP Partner Pack](https://github.com/OfficeDev/PnP-Partner-Pack)
	* Code polishing
	* Included simple start-up templates
	* Improved documentation based on community input

### PnP Guidance articles ###
The [PnP Guidance](https://github.com/OfficeDev/PnP-Guidance) repository has been setup for working on articles. Part of these articles are already available on [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx) and more will follow. Everyone can contribute or update these articles via updating them in GitHub and the changes will flow back to [MSDN](https://msdn.microsoft.com/en-us/library/office/dn904529.aspx) once the synchronization setup has been completed.

During this month we did some general updates on the articles, but there's no actual new guidance published. You can easily find the relevant guidance for you using our [search tool at dev.office.com](http://dev.office.com/patterns-and-practices-resources#?filters=Guidance).

There's already a significant amount of articles that has been added to the **[PnP MSDN section](http://aka.ms/OfficeDevPnPMSDN)** at http://aka.ms/OfficeDevPnPMSDN


### PnP Guidance videos ###
We did release one new guidance video during this month on top of the new web cast videos mentioned already above in this blog post. You can find all PnP videos from our Channel 9 section at http://aka.ms/OfficeDevPnPVideos. This location contains already significant amount of detailed training material, demo videos and community call recordings.

- [PnP Partner Pack - Setup and configuration](https://channel9.msdn.com/blogs/OfficeDevPnP/PnP-Partner-Pack-Setup-and-configuration)

## Key contributors for the January 2015 release
Here’s the list of active contributors (in alphabetical order) during past month in PnP repositories. This was holiday season and still we had significant amount of contributions from the community, whcih we are highly greatful. PnP is really about building tooling togther with teh community for the community, so your contributions are highly valued cross the Office 365 customers, partners and obviously also at Microsoft. 

**Thank you for your assistance and contributions from the behalf of the community. You are making a difference!**

* Arjan Cornelissen (Sogeti) - [arjancornelissen](https://github.com/arjancornelissen)
* Arto Kaitosaari (Affecto Oy) - [@artokai](https://twitter.com/artokai)
* Bill Ayers (Flow Simulation Ltd.) - [@SPDoctor](https://twitter.com/SPDoctor)
* Brian McCullough - [@bpmccullough](https://twitter.com/bpmccullough)
* Bob German (BlueMetal) - [@Bob1German](https://twitter.com/Bob1German)
* Daniel Laskewitz (Sogeti) - [@laskewitz](https://twitter.com/laskewitz)
* Erwin van Hunen (Rencore) - [@erwinvanhunen](https://twitter.com/erwinvanhunen)
* Ivan Vagunin (KnowIt) - [@ivagunin](https://twitter.com/ivagunin)
* Justas Černiauskas (Affecto LT) - [@jcerniauskas](https://github.com/jcerniauskas)
* Lars Fernhomberg - [lafe](https://github.com/lafe)
* Michael Schau (WorkPoint A/S) - [@SchauDK](https://twitter.com/SchauDK)
* Mårten af Sandeberg (KnowIT) - [afsandeberg](https://github.com/afsandeberg)
* Ozmab GitHub alias - [ozmav](https://github.com/ozmav)
* Pascal Berger (IOZ AG) - [pascalberger](https://github.com/pascalberger)
* Paolo Pialorsi (PiaSys.com) - [@PaoloPia](https://twitter.com/PaoloPia)
* pdemro GitHub alias - [pdemro](https://github.com/pdemro)
* Radi Atanassov (OneBit Software) - [@RadiAtanassov](https://twitter.com/RadiAtanassov)
* Raja Shekar Reddy Bhumireddy (InfoSys) - [rajashekarusa](https://github.com/rajashekarusa)
* Roydon Gyles-Bedford - [rgylesbedford](https://github.com/rgylesbedford)
* Tim Hills (Arceau Solutions) - [Arceau](https://github.com/Arceau)
* Tobias Zimmergren (Rencore) - [zimmergren](https://twitter.com/zimmergren)

Here’s the list of Microsoft people who have been closely involved on the PnP work during last month.

* Antons Mislevics (Microsoft)
* Bert Jansen (Microsoft) - [@O365Bert](https://twitter.com/O365Bert)
* Brian Michely (Microsoft) - [@brianmichely](https://twitter.com/brianmichely)
* Dan Budimir (Microsoft) - [MSDN blog](http://blogs.msdn.com/b/boodablog)
* Frank Marasco (Microsoft) - [@frank_marasco](https://twitter.com/frank_marasco)
* Jeremy Thake (Microsoft) - [@jthake](https://twitter.com/jthake)
* Koen Zomers (Microsoft) - [koenzomers](https://twitter.com/koenzomers)
* Kiki Shuxteau (Microsoft)
* Patrick Rodgers (Microsoft)
* Ron Tielke (Microsoft)
* Sami Nieminen (Microsoft)
* Simon Jaeger (Microsoft) - [@simonjaegr](https://twitter.com/simonjaegr)
* Steve Walker (Microsoft) - [@sharepointing](https://twitter.com/sharepointing)
* Vesa Juvonen (Microsoft) - [@vesajuvonen](https://twitter.com/vesajuvonen)

# Latest statistics
Here's some statistics from the PnP, PnP PowerShell and PnP Sites Core (core component) repository. There's visible impact of the GitHub re-structuring, which means that traffic and contributions are divided between multiple repositories.

### Statistics from PnP repository
Due holiday season small drop on the visitor numbers, but that's as expected. In general traffic from PnP repository has also moved to other repositories after the splitting happened autumn 2015, whihc is as planned.

![](http://i.imgur.com/NDD4O0P.png)

![](http://i.imgur.com/Gjih4cp.png)

### PnP Sites Core repository

![](http://i.imgur.com/UDJ7gic.png)

![](http://i.imgur.com/tpgD9o5.png)

### PnP PowerShell repository

![](http://i.imgur.com/VyTm2Ih.png)

![](http://i.imgur.com/jrtnycI.png)

See [About Repository Graphs](https://help.github.com/articles/about-repository-graphs/) for more details on above statistics.

# Next steps #
* January 2016 monthly community call is on 12th of January at 8 AM PST for latest release details with demos - Download invite from http://aka.ms/OfficeDevPnPCall. 
* Following master merge will happen on 5th of February and February community call is on 9th of February 2016 

