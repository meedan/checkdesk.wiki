# Checkdesk Platform

## Main features
- multi-tenant, self-service
- cross-tenant view of report verification activity
- task-oriented "netizen" platform (including reputation system)
- decentralized secure database?

## Software architecture guidelines
- extend or reimplement micro-tasking system e.g. [PyBossa](http://pybossa.com/)
- use [microservice architecture](http://martinfowler.com/articles/microservices.html) instead of monolothic Drupal
- use 3rd party services unless integration effort + running cost > maintenance savings

## Main components
- multi-tenant self-service framework
- media ingestion + embedding using [Embedly](http://embed.ly/) or [Iframely](https://iframely.com/) + 
- task routing based on user skills, reputation, prefererences
- online collaboration on task pages e.g. [TogetherJS](https://togetherjs.com/)
- user reputation system based on user feedback + automatic evaluation
- social media integration, inbound (bots) and outbound (sharing)
- activity feed e.g. [Stream](http://getstream.io)
- Web + mobile interfaces
- task output publishing + analyics tracking
