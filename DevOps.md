#GSA Digital Service (GSADS) DevOps

##Server Setup for GSADS
- CTO paid version of [cloud.gov](https://dashboard.fr.cloud.gov) offering two gsa-cto environment with unlimited sandboxes (and supposedly one full-scale production application)
- User should login with gsa.gov account invoking the 2FA
- Naming convention of sandbox should include project and/or developer name to all for identification of who setup the container

***

##App Management
- Clone a basic [NodeJS app](https://github.com/jfredrickson5/DevOps-test-node)

###Cloud.gov
####Use

####Cost

####Setup
- Setup a “standard” environment with GitHub, CI, Auto Testing (later adding in CD and metrics)
- Example with GitHub, CI, CD: [simple NodeJS app](https://github.com/jfredrickson5/DevOps-test-node)
- Github repo with dev, test, prod code

#####Continuous Integration (CI)
- Common setup is to have one branch per environment (dev, test, prod)
   - Devs commit to dev branch
   - When code is ready for UAT, merge it from the dev branch into test branch
   - When ready for prod, merge from test into prod branch
- Configure CI/CD tool (e.g., Travis) to detect Git pushes
- CD tool deploys to environments based on which branch was updated (e.g., commit/push to test branch results in auto deploy to test environment)

#####Testing
- Template testing file/instructions so at a minimum check for consistency in code?

#####Database integration
- Types, connections, etc.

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