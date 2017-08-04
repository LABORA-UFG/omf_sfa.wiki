In order to configure a Central Broker, we have to add a **central_broker** configuration block as shown bellow. The subauthorities contains a list of sub-brokers, which responds to Central Broker's resquests. Each subauthority has a domain name, the address of its REST interface, the user certificate and the user key (the same generated for User RC of Nitos Testbed).

```ruby
central_broker:
  enabled: true
  subauthorities:
    - domain:  labora:ufg:br
      address: https://192.168.1.9:8001/
      cert:    /root/.omf/central_broker_certs/labora_user_cert.pem
      key:     /root/.omf/central_broker_certs/labora_user_cert.pkey
    - domain:  labora2:ufg:br
      address: https://192.168.1.10:8001/
      cert:    /root/.omf/central_broker_certs/labora_user_cert.pem
      key:     /root/.omf/central_broker_certs/labora_user_cert.pkey
```