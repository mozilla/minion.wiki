## Minion 0.2

This release is about front-end work and implementing the basic features so that we can invite Mozillians who work on web projects. Ideally we implement all this on top of the existing back-end and move the back-end changes forward to another iteration.

Planned deployment: Friday, May 3rd.

### Common User Stories

* <s>I want to login to Minion using Persona</s>

### Security Assurance Team Stories

* <s>I want to see an overview of all sites and a summary of their last scan results</s>
* <s>I want to see an overview of all recent scans done</s>

### Web Developer Stories

* <s>I want to see an overview of all my sites combined with a summary of the most recent scan results</s>
* <s>I want to get a detail view of a scan so that i can see all the issues found for a specific site</s>
* <s>I want to expand an issue to see in detail where that issue was found and what the exact problem is</s>
* <s>I want to be able to start a scan when I have made changes to a deployed site</s>

See full stories at [User Stories](https://github.com/mozilla/minion/wiki/User-Stories)

## Minion 0.3

This release is about moving the backend to a queue based design that will allow us to schedule multiple scans and run plugins in a distributed manner.

### Minion Operational Stories

* I want to be able to easily spin up extra servers to scale Minion horizontally
* I want to be able to schedule scans to run on a regular basis

## Minion 0.4

This release is about creating (command-line?) tools to administer Minion. More fancy tools will be created later, we will start with command line based tools to do basic administration. It also includes site ownership mechanism.

### Security Assurance Stories

* I want to optionally enable proof of site-ownership

* I want to be able to invite Web Developers to use Minion
* I want to be able to add sites to Minion and create specific test plans for those sites
* I want to be able to give Web Developers access to test plans for specific sites

* I want to define groups of users
* I want to easily group users together. For example a team or a company.
* I want to give a group of Web Developers access to test plans for specific sites

## Minion 0.5

This release is about rolling out Minion for internal use.

## Minion 0.6

This release is about metrics and providing reports that give us insight in the usage of Minion and the kind of web security bugs we are dealing with.

### Security Assurance Team Stories

*  I want to see how often Minion is used

## Minion 0.7

This release is about plugins and plugin results.

## Minion 0.8

This release is about providing a user interface that is appropriate for a public facing site.

## Minion 0.9

This release is about better integration with a cloud server provider so that we can dynamically scale Minion up when there is more demand than capacity.

## Minion 1.0

This release is about making Minion available to the wider public.
