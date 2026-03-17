- new App & App Source
    - Name: frappe
    - Title: Frappe
    - check Frappe & enabled & public
    - repostory URL: https://github.com/frappe/frappe
    - Branch : version-15
    - Version : \[Version 15\]
    - approve the release created after saving
    
- Release Group, candidate server ( deploy server & setup bench ) 
    1. Name it V-15.
    2. Version: Select Version 15
    3. Team: Administrator
    4. Tick: Emabled, Default (Lets make v15 default). You may leave Public off.
    5. Under servers, add a row and select your app server: f1.example.com
    6. Under Build server: select f1.example.com
    7. Go to Apps tab.
    8. Under Apps table, add new rows as required and select all the apps (in App column) that you want to make available in this release group.
    9. In Source column, carefully select the app sources for version -15. Go to app source doctype to confirm the names if necessary.
    10. Then save.
    11. Then click on Actions → Create Deploy Candidate.
    12. Open the deploy candidate and Click on Deploy → `Schedule Build and Deploy.`
    13. Open the Deploy Candidate Build
    15. if server is pending run  `bench worker --queue build`


- Marketplace App Plan 
	- check `enabled`
	- TItle
	- App
	-  Interval
	- Pricing (INR & USD )
	- Available On Versions
	- Features

- MarketPlace App
	- App
	- Tite
	- Team
	- Route 
	- Check `Frappe Approved `
	- Supscription Type
	- Sources
	- Description, Long Description ( in Description )
	- Website, Support, Documentatino, Privacy Policy, Terms of Service (in support Links)
	- status : Published, Review Stage: Ready to Published (in Review)
	- Attachment : app image 


