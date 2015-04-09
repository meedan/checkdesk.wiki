## Main features
- media-oriented netizen collaboration platform
- multi-tenant, self-service
- permission-controlled cross-tenant access of task activity
- monetary sponsorship

## Software architecture guidelines
- extend or reimplement micro-tasking system e.g. [PyBossa](http://pybossa.com/)
- use [microservice architecture](http://martinfowler.com/articles/microservices.html) instead of monolithic Drupal
- use 3rd party services unless integration effort + running cost > maintenance savings

## Main components
- multi-tenant self-service framework, e.g. [Medium](http://medium.com)
- media ingestion e.g. metadata extraction, language detection, etc. using background processor e.g. [Storm](https://storm.apache.org/)
- media embedding e.g. [Embedly](http://embed.ly/), [Iframely](https://iframely.com/)
- task routing based on user skills, reputation, prefererences + media item attributes
- online collaboration on task pages e.g. [TogetherJS](https://togetherjs.com/)
- user reputation system based on user feedback + automatic evaluation
- social media integration, inbound (bots) and outbound (sharing)
- activity feed e.g. [Stream](http://getstream.io)
- desktop + mobile interfaces
- task output publishing + analyics tracking
- payment + accounting integration
