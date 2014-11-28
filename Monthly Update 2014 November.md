Office 365 Developer Patterns and Practices project was announced on end of July 2014 and there has been tremendous interest for the project since, which has been great. We have received lot of valuable contributions from community and input on the overall planning. This wiki page is collecting the highlights from past month.

Be sure to also check the latest discussions from the [Office 365 Patterns and Practices Yammer group](http://aka.ms/OfficeDevPnPYammer) at [http://aka.ms/OfficeDevPnPYammer](http://aka.ms/OfficeDevPnPYammer).

## Latest changes

* **NuGet packages are available!** For SharePoint Online (version 16) use the [OfficeDevPnP.Core](https://www.nuget.org/packages/OfficeDevPnPCore16/) NuGet package, for SharePoint On-Premises use the [OfficeDevPnP.Core (on-premises)](https://www.nuget.org/packages/OfficeDevPnPCore15/) package
* [PnP Core](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core): Lots of refactoring done to improve code quality and completeness
* [PnP Core](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core): WebAPI 2 support has been added
* [PnP Core](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core): Improved publishing support
* [PnP Core](https://github.com/OfficeDev/PnP/tree/master/OfficeDevPnP.Core): Refactoring of the branding code, now allows for recursive apply of master pages and themes
* New sample **[Core.DocumentPicker](https://github.com/OfficeDev/PnP/tree/master/Components/Core.DocumentPicker)** allows to select documents from a library
* New sample **[Core.JSOM.Minicalendar](https://github.com/OfficeDev/PnP/tree/master/Samples/Core.JSOM.Minicalendar)** SharePoint hosted app that shows calendar data
* New sample **[Workflow.CustomEvents](https://github.com/OfficeDev/PnP/tree/master/Samples/Workflow.CustomEvents)** shows how to create a workflow that waits for a custom event, which will be raised by a custom Page via JavaScript and using the JavaScript Client Object Model (JSOM) for the Workflow Services Manager library
* New sample **[UserProfile.Manipulation.CSOM](https://github.com/OfficeDev/PnP/tree/master/Samples/UserProfile.Manipulation.CSOM)** Shows how to use the new CSOM API to update user profile properties
* New scenario **[Core.Services.Authenticate](https://github.com/OfficeDev/PnP/tree/master/Scenarios/Core.Services.Authenticate)** allows to seamlessly transfer the callers client context to a WebAPI 2 service
* New scenario **[Provisioning.SiteModifier](https://github.com/OfficeDev/PnP/tree/master/Scenarios/Provisioning.SiteModifier)** shows how an app can be used to provide a dialog box in which users can make selections of artefacts to be added to the site the moment they need it
* Extended solution **[PowerShell.Commands](https://github.com/OfficeDev/PnP/tree/master/Solutions/PowerShell.Commands)** several additional commands (publishing / javascript injection)
* Miscellaneous: folder **[documentation/Community Calls](https://github.com/OfficeDev/PnP/tree/master/Documentation/Community%20Calls)** contains the decks of the monthly community calls

## Key contributors during November 2014
Here’s the list of most activate contributors (in alphabetical order) during the months October and November. We are looking forward to continue working with such a talent and hope to get more additional people involved on this joint effort o help the community in the transition towards Office 365 and SharePoint app model techniques.

* Cory Peters (http://www.corypeters.net)
* Eric Skaggs (http://www.skaggej.com)
* Erwin Van Hunen (Knowit AB) - [@erwinvanhunen](https://twitter.com/erwinvanhunen)
* Henrik Gustafsson (Happy Solutions AB) - [@SharePointHenke](https://twitter.com/SharePointHenke)
* Luis Valencia (http://www.luisevalencia.com)
* Paolo Pialorsi (PiaSys.com)
* Patrik Björklund (Alloc IT) - [@pbjorklund](https://twitter.com/pbjorklund)
* Sly Gryphon (Readify) - [sgryphon](https://twitter.com/sgryphon)
* Stijn Neirinckx
* Vardhaman Deshpande (Content and Code) - [vrdmn](https://twitter.com/vrdmn)

Here’s the list of Microsoft people who have been closely involved on the PnP work during last month.

* Bert Jansen (Microsoft) 
* Brian Michely (Microsoft) - [@brianmichely](https://twitter.com/brianmichely)
* Daniel Budimer (Microsoft)
* Frank Marasco (Microsoft) - [@frank_marasco](https://twitter.com/frank_marasco)
* Jeremy Thake (Microsoft) - [@jthake](https://twitter.com/jthake)
* Richard diZerega (Microsoft) - [@richdizz](https://twitter.com/richdizz)
* Suman Chakrabarti (Microsoft) - [@sumanch](https://twitter.com/sumanch)
* Steve Walker (Microsoft) - [@sharepointing](https://twitter.com/sharepointing)
* Vesa Juvonen (Microsoft) - [@vesajuvonen](https://twitter.com/vesajuvonen)

# Latest statistics
Here's some statistics from the PnP repository. It's great to see for example how our punch card looks like, since it proofs that this is truly a global effort with contributions 24/7.

### Contributions

![](http://i.imgur.com/4aoXz6N.png)

### Traffic

![](http://i.imgur.com/wF6X1G0.png)

### Punch Card

![](http://i.imgur.com/DXQv9G7.png)
