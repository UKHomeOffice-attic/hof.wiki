# The HOF Roadmap

## Goals
* **Make HOF easier to use**: where appropriate, offer a structured means of avoiding the need to copy over boilerplate code. Update documentation and examples to help with the learning curve and increase knowledge share.

* **Provide a full feature set**: Within the scope of *forms*, increase the number of features HOF can satisfy based on demand and use-case.

* **Play well with others**: meet regularly with HOF stakeholders to continually finesse the proposed future of HOF and reach consensus on unresolved issues.

## Areas of focus

### Replace Boilerplate
* Developers need not copy a version of the example form to create a new service with HOF
* Replace the boilerplate code with a configurable function for default-ish build

### Make Emails simpler
* Investigate service (API) 
* Abstract the email adapter code as used by BRP to a HOF module
* Create a template for iterating over email data to mitigate large swathes of duplication

### Improve Journey Forking
* Remove prereqs
* Update invalidates
* Fix how backlinks work
* Move forking to HMPO code, wizard of controller
* Can forks be sub-form/wizards?

### Frontend toolkit
* Remove gov uk sass and install as package.json dependency

### Upgrade to ES6 
* Upgrade all HOF modules to use ES6
* Upgrade all build configurations to run against ES6 supporting node versions

### Improve HOF-Example-Form
* Keep the examples updated with the latest changes to the HOF ecosystem
* Use the example forms as a testing benchmark. I.e. When changes are made to a HOF component, update the example form against them and run it's tests
* Use Heroku to host the example form

### Document Contribution Guidelines
* Keep maintained and accurate
* Mention “Present features in HOF Example form"
* Mention Istanbul coverage for new HOF components and meet a level of cover for existing modules
* Using npm version
* Tagging build

### Present
* Talk to other government departments about HOF
