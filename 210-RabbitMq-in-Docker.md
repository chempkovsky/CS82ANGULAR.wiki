#### [ Notes ](#Notes)

## Notes
- Read the [article](https://hub.docker.com/_/rabbitmq)
  - Pull RabbitMq
    - `docker pull rabbitmq`
  - hostname
    - `docker run -d --hostname my-rabbit --name some-rabbit rabbitmq:3`
  - default user and password
    - `docker run -d --hostname my-rabbit --name some-rabbit -e RABBITMQ_DEFAULT_USER=user -e RABBITMQ_DEFAULT_PASS=password rabbitmq:3-management`
  - default vhost
    - `docker run -d --hostname my-rabbit --name some-rabbit -e RABBITMQ_DEFAULT_VHOST=my_vhost rabbitmq:3-management`
  - Management Plugin
    - `docker run -d --hostname my-rabbit --name some-rabbit rabbitmq:3-management`
    - `docker run -d --hostname my-rabbit --name some-rabbit -p 8080:15672 rabbitmq:3-management`
  - We can export ready-to-use RabbitMq definitions to a file
    - `rabbitmqctl export_definitions C:\tmp\defs.json --format json`
    - read [Definition Import at Node Boot Time](https://www.rabbitmq.com/definitions.html#import-on-boot)
    - We can import RabbitMq definitions
      - with Docker `COPY`-command
      - with bind-mount. Read [Docker Configs](https://docs.docker.com/engine/swarm/configs/)