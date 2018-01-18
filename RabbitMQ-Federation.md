## Installing [Federation Plugin](https://www.rabbitmq.com/federation.html)

The federation plugin is included in the RabbitMQ distribution. To enable it, use rabbitmq-plugins:
```
$ rabbitmq-plugins enable rabbitmq_federation
```

When using the management plugin, you will also want to enable rabbitmq_federation_managemen:
```
$ rabbitmq-plugins enable rabbitmq_federation_management
```

Restart the rabbitmq-server to enable this service in interface:
```
$ /etc/init.d/rabbitmq-server restart
```

## Configuring

1. Add a policy to the federation in `Admin > Policies`.
2. In `Add / update a policy` complete the following fields:
   - Name: `federation`
   - Pattern: `^(?!.*amq).*$`
   - Apply: `Exchanges and queues`
   - Definition: `federation-upstream-set` = `all`
   - Priority: `0`

