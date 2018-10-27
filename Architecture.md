For now the project should consist of one monolitic service that uses Postgres as RDBMS, Redis for caching data and Solr for storing comments.

Later I should split it to several monoprofile services (sush as data access service, API service, etc.) that use RabbitMQ for communication.