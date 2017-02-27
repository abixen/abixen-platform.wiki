# Central logging using Docker Compose
When using [[docker-compose|Running-on-Docker]] to launch Abixent Platform you can use ELK stack (Elasticsearch, Logstash and Kibana) to browse logs from all components.

## Setting up 
All components required to run ELK stack should be already running, as they are a part of docker-compose configuration. 

You need to however initialize Kibana by opening [http://localhost:5601](http://localhost:5601) and choosing field with timestamp.