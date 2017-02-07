#GSA Digital Service (GSADS) DevOps

##Approach
This outlines GSADS's approach to implementing DevOps.  Our plan is to use one of two platform options (cloud.gov or BSP) providing a modern cloud hosting solution with development tools.  In almost all cases, GSADS will perform the work to replatform current solutions or use these solutions as a starting point for application modernization and development.  

Teams in/outside of GSA can take the information provided in this wiki and create their own environments.

***

##DevOps Setup

###Cloud.gov

####Use
- PaaS on top of Amazon Web Services exposing specified technologies (not all AWS stack or all legacy government tools)
- Used for hosting applications in the cloud that adhere to open standards and DevOps - cloud solution, open source software with configuration management, CI/CD, auto testing, open databases
- Best for static sites and simple web/mobile applications
- Simple static sites (no database) can also use [Federalist](https://federalist.18f.gov/) - an 18F platform on top of cloud.gov that is cheap and easy to implement (think WordPress for government)

####Cost
- CTO paid version of [cloud.gov](https://dashboard.fr.cloud.gov) offering gsa-cto environment with unlimited sandboxes (and supposedly one full-scale production application) - $20,000/yr

####Container Setup
- Setup a “standard” environment with GitHub, CI, Auto Testing (later adding in CD and metrics)
- User should login with gsa.gov account invoking the 2FA
- Naming convention of sandbox should include project and/or developer name for identification of who or why the contain was established

####Configuration Management (CM)
- Example with GitHub w/ CI: [simple NodeJS app](https://github.com/jfredrickson5/DevOps-test-node)
- Common setup is to have one branch per environment (dev, test, prod)
   - Devs commit to dev branch
   - When code is ready for UAT, merge it from the dev branch into test branch
   - When ready for prod, merge from test into prod branch

####Continuous Integration (CI)
- Configure CI/CD tool (e.g., Travis) to detect Git pushes
- CD tool deploys to environments based on which branch was updated (e.g., commit/push to test branch results in auto deploy to test environment)

####Testing
- Template testing file/instructions so at a minimum check for consistency in code

Can be done at different stages - pre-commit, pre-push

PhantomJS - for javascript and interface testing  
Screener - for visual regression testing  
Brakeman - for security testing of Ruby on Rails apps  
HTML Proofer - for testing rendered HTML  
Hound - for testing style guide violations  
JSHint - JavaScript linter  
Rubocop - Ruby static code analyzer  
Stylelint - style linter  
ESLInt - JavaScript linter  
PageSpeed  
CasperJS  
Phantom JS  
Wraith  
Ghost Inspector  

####Database integration
- MySQL and PostGres - open source databases, these are native to Cloud.gov
- How to connect to these DBs - example(s)

####Stay Connected
- [Subscribe](https://cloud.gov/#updates) to updates from the cloud.gov team
- [Request to join](https://chat.18f.gov/) the #devops-public channel on TTS slack

###Business Service Platform (BSP)
- Coming soon!

***

##Resources
- [Cloud.gov](https://login.cloud.gov/login) - general instance, paid version allows for agency/org specific instance like GSA DS version
- [12factor.net](https://12factor.net/)  
- [The Phoenix Project](https://www.amazon.com/Phoenix-Project-DevOps-Helping-Business/dp/0988262592)  
- [The DevOps Handbook](https://www.amazon.com/DevOps-Handbook-World-Class-Reliability-Organizations/dp/1942788002/ref=sr_1_1?s=books&ie=UTF8&qid=1484322195&sr=1-1&keywords=devops+handbook)  
- [DevOps Tools](https://github.com/showcases/devops-tools) (GitHub Showcase)  


##