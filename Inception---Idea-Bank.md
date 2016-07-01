### Ideas Bank

***

**Introduction**
During the inception, we generated lots of ideas. While not all are immediately feasible or appropriate for Vested World, it’s helpful to catalog all ideas for inspiration and aspiration. These ideas are written in “agile story” form to capture a description of a software feature from an end-user perspective. The user story is a simplified version of a requirement that describes the type of user, what they want to do.

**CMS**
Need a content management system to add various types of content, from investor education to research reports. 

* Admin can modify homepage information
* Admin can add new pages
* Admin can upload information to the site
* Admin can create country profiles and update reports associated with those countries 
* Admin can create a general FAQ item
* User can view general FAQs


**How does this platform work? (Content)**

This section of ideas are likely generated as CMS content but broken out here as it’s important information for potential users and investors.

* Investors are going to be investing in a Delaware LLC
* Depending on the investment they may route it through Mauritius for tax purposes
* Minimum investment is ,000 USD,  allows investors to invest up to a specific amount on a deal-by-deal basis 
* Creating a secondary aftermarket, how the IPO process should work
* Exclusion list, aka the things we won't invest in
* Effective Social Governance (ESG) principles 
* Special terms: ratchet, or liquidation preferences
* Other investment and legal disclosures


***

### User Flow // Functionality Areas

**Registration & Authentication**
* User can signup/login with email
* User can signup/login with Linkedin
* User can signup/login with Angel List
* User can submit a form to invest in Vested World - http://500.co/invest/
* User can submit some information that allows us to filter or curate a list of opportunities for them (location, risk tolerance, industry vertical)
* Invested in an investment platform before?
* User submits some information that allows us to filter or curate a list of opportunities for them (location, risk tolerance, industry vertical)
* User can verify they are accredited before signing up on the platform
* User can verify they are accredited after signing up to see areas of the site that aren’t for accredited investors 
* User can realtime chat with a Vested World Admin via a javascript plugin - ie. https://www.intercom.io/
* User can submit form to schedule a demo that responds with a calendar invite 

**Accreditation**
* User can submit information to prove accreditation
* System limits information to users who aren't accredited on an opportunity

**Searching for Opportunities**
* User can view a list of opportunities
* User can filter opportunities based on various metrics
* User can search for opportunities
* User can view opportunities on a map
* User can save searches/filters
* User can create alerts for for searches/filters that send them an email when a new opportunity matches that alert
* User can request to learn about more opportunities by requesting information from the vested world admins if they don’t find what they are looking for. They also might be able to just do this on their own 

**Individual Opportunities**
* User can view documents related to an opportunity
* User can commit to a transaction by indicating the amount they want to invest in an opportunity (questions: is this binding and can they back out?)
* Special, admin-vetted users can CRUD opportunities and add information about an opportunity
* System marks an opportunity as closed
* User can opt-out of displaying that they invested in an opportunity
* User can view the Vested World contribution
* User can submit that they are interested in investing with the amount and contact information
* User can access documents associated with their investment
* User can upload signed information to the site

**Individual Opportunity Q&A**
* User can view Q&A about the opportunity (admin is notified when a question is asked)
* Admin can tag/categorize Q&A about an opportunity
* Admin can delete Q&A that has been submitted
* Users can up vote responses so they are more prominently displayed
* System flags potential spam

**Opportunity Management**
* Admins can set the minimum investment amount
* Admin can create, edit, update, delete opportunities
* Admin can select who is allotted into each investment opportunity
* Admin can set the fee structure
* Admin can set the carry
* Admin can set the SPV terms (text)
* Admin can upload sample documents (subscription agreement, affidavit for accreditation
* Admin can update valuation for investments when subsequent rounds are raised
* System limits who can view quarterly reports / documents to only investors in that company
* Admin can import opportunities from a CSV file 
* Admin can import opportunities form JSON
* Admin can add press to the opportunity
* Admin can change an opportunity's status
* Admin can update a profile using a WYSIWYG

**Transaction Management**
* Admin can manage transaction documents
* Users can view documents associated with their transaction 
* Users can wire money associated with a transaction 
* Admin can display wiring information
* Admin can request money from a user
* Admin can see who hasn’t wired money yet 

**Security**
* All requests are SSL Encrypted
* User may authenticate using Two-Factor Authentication
* System locks account after X number of failed password attempts
* Display technical information about security through CMS
* Develop OWASP Security Policies
* Encrypt sensitive stored data in DB

**Integrations & Infrastructure**
* System integrates with DocuSign
* System integrates with Amazon S3
* System integrates with Amazon SES
* Setup Private Vimeo channel
* Host on Amazon Web Services

**User Profiles**
* User can view other user profiles
* User can add profile information 
* User can upload a photo 
* User can sync their AngelList investments
* User can view other industries, skills, investments, etc.
* User can follow or subscribe to things they are doing
* System notifies user when they have been followed
* System notifies users when there is activity on someone you follow
* Admin can create users 
* Admin can manage user roles
* Admin can mark a user as accredited
* Admin can view a dashboard of all users
* Admins can reset individual user passwords

**User Dashboard**
* User can view deals they have been in
* User can view deal performance over time
* User can view quarterly financial information and updates on each opportunity
* User can view non-standardized updates each time period
* User can add information to their profile, including skills
* User can add more detailed preferences
* User can indicate willingness to become an advisor
* System chart investment amounts, dates, etc.
* System displays the amount of money invested in these areas
* User can choose privacy settings for profile 

**Job Opportunities**
* A user can create/edit job opportunities 
* An admin can approve job opportunities
* An admin can create/edit job opportunities 

**Analytics**
* Implement Mixpanel for customer analytics
* Implement Crazy Egg for Behavior Analysis 
* Implement tracking funnels for key activities like registration, commitments

**Additional Admin Functions**
* Admin can upload sitewide documents 
* Admin can send emails about opportunities
* Admin has a dashboard of all current information and todos
* Admin can review submitted investment opportunities 
* Admin is notified when there is a commitment 


