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

### Central Broker

Edit the file `/etc/omf_ec/config.yml` adding the following parameters:
```ruby
communication:
  federate: true
  domain: exp
```

#### Create a policies that send federated experiments to all upstreams.
1. Add a policy to the federation in `Admin > Policies`.
2. In `Add / update a policy` complete the following fields:
   - Name: `fed-exp-federation`
   - Pattern: `^(fed-exp*).*$`
   - Apply to: `Exchanges and queues`
   - Definition: `federation-upstream` = `all`

#### Create a policies that send to specific federated upstreams (e.g., UFRJ).
1. Add a policy to the federation in `Admin > Policies`.
2. In `Add / update a policy` complete the following fields:
   - Name: `ufrj-federation`
   - Pattern: `^(fed-ufg-br*).*$`
   - Apply to: `Exchanges and queues`
   - Definition: `federation-upstream` = `ufrj-upstream`

#### Crete a federation upstreams (e.g., UFRJ).
1. Add a federation upstream in `Admin > Federation Upstreams`.
2. In `Add a new upstream` complete the following fields:
   - Name: `ufrj-upstream`
   - URI: `amqp://testbed:testbed@10.129.11.206`
   - Expiry: `1000` ms
   - Max hops: `1`

### Fibre Node

#### Create a policies that send federated experiments to all upstreams.
1. Add a policy to the federation in `Admin > Policies`.
2. In `Add / update a policy` complete the following fields:
   - Name: `fed-exp-federation`
   - Pattern: `^(fed-exp*).*$`
   - Apply to: `Exchanges and queues`
   - Definition: `federation-upstream` = `all`

#### Create a policies that send to upstreams of **central broker**.
1. Add a policy to the federation in `Admin > Policies`.
2. In `Add / update a policy` complete the following fields:
   - Name: `ufrj-federation`
   - Pattern: `^(fed-ufrj-br*).*$`
   - Apply to: `Exchanges and queues`
   - Definition: `federation-upstream` = `central-upstream`

#### Crete a **central broker** federation upstreams.
1. Add a federation upstream in `Admin > Federation Upstreams`.
2. In `Add a new upstream` complete the following fields:
   - Name: `central-upstream`
   - URI: `amqp://testbed:testbed@10.128.0.210`
   - Expiry: `1000` ms
   - Max hops: `1`

```ruby
communication:
  federate: true
  domain: <island_domain>
```
/etc/omf_rc/config.yml

<island_domain>: e.g., ufg.br, ufrj.br, etc.


