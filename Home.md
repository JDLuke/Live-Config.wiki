# Welcome to the Live-Config wiki!

Live Configuration is a lightweight key-value data provider which relies on a backing persistent event store.  As of this writing Apache Kafka is the only supported store.

Key features include:
* Configurable seek id for use at service startup.
* Simple scaling.  Two or more instances can run together.
* RESTful interface endpoints for adding configuration values.

This project was inspired due to a confluence of ideas.  I was watching Devoxx conference talks about Microservices, event sourcing, and Kafka.  I had a running Kafka instance on my laptop.  I had a project at work where configuration was an open question.  Stir those together and keep them in a warm place for a while and this is what I got.

Spring Boot Actuator is also incorporated into the service, and as of this writing it exposes far more than it really needs to.  This will be tweaked over time in an effort to provide useful information to management interfaces.
