### Quality Assurance (QA) server configuration

* Create virtual hosts for each domain
* Obtain and apply SSL certificates to each domain
* Reprovision the server to apply new configuration


### Production server preparation

* Create virtual hosts for each domain (IT)
* Obtain and apply SSL certificates to each domain (IT)
* Create origin host domain for public-facing domains (IT)
* Add new public-facing domains to SSL certificate in Akamai
* Setup configuration for public-facing websites in Akamai


### Design, Development and Approval

The design, development, and approval process is carried out on the Quality Assurance (QA) server.

* Content Management System (CMS) configuration
* Development of website back-end
* Design and development and website front-end
* Editorial creation and input of website content in CMS
* Final approval of functionality, design, and content



### Migration to production server

In preparation for launch, the site will be migrated to the production server.

__Q: how long before launch? how do we avoid the mess that was the public safety site?__

* Migration from QA to production server
  * Deploy code to production (see [Deployment Schedule](https://github.com/johnshopkins/wikis/wiki/Deployment-Schedule))
  * Migrate QA database to production database
  * Migrate QA file uploads to production server
  * Sync file uploads to Akamai
* Test production server by spoofing local hosts files to production server
* Add internal DNS to public-facing websites (IT)
* Test Akamai configuration
* Schedule security scan with Network Security - scan takes about a day once it is scheduled (IT)
* Run security scan and mitigate any issues (IT)


### Launch

* Add external DNS to public-facing websites (IT)

