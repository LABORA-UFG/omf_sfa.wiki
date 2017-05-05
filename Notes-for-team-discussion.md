# Central Broker problems notes:
- Central Broker does not have its own resources. Is that what we want?
    - If we add resources to a Broker before configuring it has a Central Broker, the resources are added with no problem. But when we configure it as a Central Broker, it does not return that resources anymore. The resources are maintained in its database, but are not listed in advertisement.
- Central Broker does not maintain a copy of the subauthorities resources. If a subauthority is down, its resources are not listed in advertisement.
     - <span style='color:red'>Not a priority: cache for list of resources</span>
- Central Broker does not answer properly to REST requests.
- Central Broker accepts different subauthorities with the same certificate.