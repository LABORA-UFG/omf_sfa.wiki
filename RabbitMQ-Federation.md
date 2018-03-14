## Install [Federation Plugin](https://www.rabbitmq.com/federation.html)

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

## Configure

### Policies
1. Add a policy to the federation in `Admin > Policies`.
2. In `Add / update a policy` complete the following fields:
   - Name: `federation`
   - Pattern: `^(?!.*amq).*$`
   - Apply: `Exchanges and queues`
   - Definition: `federation-upstream-set` = `all`
   - Priority: `0`

### Federation Upstreams
1. Add a federation upstream in `Admin > Federation Upstreams`.
2. In `Add a new upstream` complete the following fields:
   - Name: `RabbitMQ X`
   - URI: `amqp://user:password@ip_address`
   - Expiry: `1000` ms
   - Max hops: `5`

### Central Broker
Create a policies that send federated experiments to all upstreams.
1. Add a federation upstream in `Admin > Federation Upstreams`.
2. In `Add a new upstream` complete the following fields:
   - Name: `fed-exp-federation`
   - Pattern: `^(fed-exp*).*$`
   - Apply to: `Exchanges and queues`
   - Definition: `federation-upstream` = `all`

