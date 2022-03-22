## What is GitHub?
GitHub is a full project and code repository management system. Its main feature is the code repository system, but it also provides features for project task tracking and wiki.
It uses a .gitignore file, that specifies which files would not be included when the project source files are checked in.

## Repository Branches
Each repository should have the following branches:
	• Master
	• Release
	• Development

The initial aim is to always have a Master branch that always contains a deployable version of the application or service.

The Development branch would be the instance of the code that developers work with directly to implement change and feature requests. This branch would be fetched and later merged with the Release branch for testing and pre-deployment checks. When pulling a Release branch, its name should be given in the following format:

[developer's initials]-[feature name]

For example:
mj-login-screen
or:
es-main-application-view

Opinions differ on how often code should be checked in. Some developers would recommend performing the action at the end of each day. Others recommend committing only code for working and completed features.


## Repository Naming
Repository names should be entirely in lower-case, with words separated by dashes. e.g.
	• usw-standards
	• recruitment-portal


## Details Needed in Commit Meesages
Essentially the purpose of a commit message is to indicate what change(s) were made and the reason for the change. While a commit message could be relatively long, this guide assumes developers will be committing their work through the command line interface with the '-m' option to append a message.

Some suggestions to follow:
Specify the type of change being committed, e.g. New Feature, Bug Fix, Style Change, Refactor, etc.


## Future Plans/Direction
Plans for unified processes across repos.

Repository names should be lower-case and descriptive of the application or service the code is for.
Every repository should have a README file.


## GitHub Wiki and Documentation
For the purposes of consistency and easy of navigation, the home page for each repository's wiki should have the following sections:
- **Description:** An overview of the application, product or service. Should be descriptive.
- **Product Eco System:** Link to the Product Ecosystem page on SharePoint.
- **SharePoint Documentation:** Link to any relevant documentation hosted on SharePoint.
- **Data Category/Categories:** What database(s) is the service interacting with? What type of data is being provided through the service?
- **Dependencies:** What other services, components and data does the service/application require to function as intended?
- **Related Applications:** Services and applications related to the one under development. For example, the repository might contain the source for a sub-project or component to be used elsewhere.

Each wiki should include the following pages:
- **Home**
- **Accessibility:** Information related to conformance with accessibility criteria, if relevant.
- **Deploying:** Environment information and deployment process. The process must be consistent and replicable. Also include details of checks prior to service deployment.
- **Maintainence Mode:** How can it be taken down for maintenance? What parts will need patching (e.g. docker images)? Does it need a maintenance mode?
- **Support:** How will the application or service be supported? What training is likely to be required? What is the process for escalating support requests? How would the service be monitored?
- **System Information:** What technologies are being used, and why are they being used in preference to others? What components and/or frameworks are being used to access the data? Are there other notable dependencies?
- **System Overview:** High-level description of the service.
- **Testing:** What testing strategies should be followed between development and production? What testing is performed by the developer, DevOps and test analysts?

