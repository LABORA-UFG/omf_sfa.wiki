# Database creation
By default, the OMF SFA Broker is capable of working with SQLite or PostgreSQL. To create the database you have to choose in Brokers configuration file (/root/omf_sfa/etc/omf-sfa/omf-sfa-am.yaml) which SGBD you want to use in the session "database info". We advise you to use PostgreSQL in prodution environments.

    # database info
    # database: sqlite://inventory.db # uncoment this option to use SQLite
    # database: postgres://<user>:<password>@<address>/inventory # uncoment this option to use PostegreSQL

After choose the SGBD you have to create the inventory database. To automatically create it in PostgreSQL you can use the option "22. Create Inventory DB in PostresSQL" of the [omf6-testbed](https://github.com/LABORA-UFG/omf6-testbed) installer script. If you want to create the database without using the installer script, you can go to /root/omf_sfa folder and type `rake -I lib db:migrate`.

# Insert resources in Inventory database
After create the Inventory database, you can insert the resources in it using the Brokers REST API. Next, we will describe the steps you need to follow to insert the resources of a default Fibre Island.

## Xen Server
To insert the Xen Server, you have to send a POST request to https://<broker-address>:8001/resources/nodes with a json, in body, describing the characterists of the server. For example, the json bellow is used to insert the UFG Xen Server. The ram parameter is in MB.

```json
{
    "name": "omf.ufg.xen",
    "hostname": "xen-ufg",
    "urn": "urn:publicid:IDN+fibre.ufg.br+node+xen",
    "domain": "fibre.ufg.br",
    "gateway": "fibre.ufg.br",
    "exclusive": false,
    "ram": "32768",
    "ram_type": "ddr3",
    "cpus_attributes": [
      {
        "name": "Intel(R) Xeon(R) CPU E5645 @2.40GHz",
        "urn": "urn:publicid:IDN+fibre.ufg.br+cpu+Intel(R) Xeon(R) CPU E5645 @2.40GHz",
        "cpu_type": "Intel(R) Xeon(R) CPU E5645 @2.40GHz",
        "cores": 24,
        "threads": 48,
        "cache_l1": "32K",
        "cache_l2": "256K"
      }
    ],
    "interfaces_attributes": [
      {
        "name": "br_cm",
        "role": "cmc",
        "mac": "90:e2:ba:54:50:c3"
      },
      {
        "name": "br_control",
        "role": "control",
        "mac": "5c:f3:fc:b6:9e:4e",
        "ips_attributes": [
          {
            "address": "10.137.0.30",
            "netmask": "255.255.0.0",
            "ip_type": "ipv4"
          }
        ]
      },
      {
        "name": "br_exp1",
        "role": "not_experimental",
        "mac": "5c:f3:fc:3b:71:f4"
      },
      {
        "name": "br_exp2",
        "role": "experimental",
        "mac": "5c:f3:fc:3b:71:f6"
      },
      {
        "name": "br_internet",
        "role": "internet",
        "mac": "5c:f3:fc:b6:9e:4c",
        "ips_attributes": [
          {
            "address": "200.137.197.231",
            "netmask": "255.255.255.0",
            "ip_type": "ipv4"
          }
        ]
      },
      {
        "name": "br_nf1",
        "role": "not_experimental",
        "mac": "90:e2:ba:54:50:c1"
      },
      {
        "name": "br_nf3",
        "role": "not_experimental",
        "mac": "90:e2:ba:54:50:c0"
      }
    ]
  }
```

## Virtual Machine Sliver Type
To insert the Virtual Machine Sliver Type, you have to send a POST to https://<broker-address>:8001/resources/sliver_type passing a json with the following structure in the body request.

```json
 {
  "name": "virtual_machine",
  "cpu_cores": 1,
  "ram_in_mb": 1024
}
```

## Disk image
To insert a disk image, you have to send a POST to https://<broker-address>:8001/resources/disk_image passing a json with the following structure in the body request. In "path" parameter, you have to put only the name of the image file.

```json
 {
  "name": "Ubuntu 16.04 LTS",
  "os": "Ubuntu",
  "version": "16.04 LTS",
  "path": "ubuntu-16.04LTS_template.img"
 }
```

## VLANs
You can use the script bin/post_vlans.rb of [omf6-testbed](https://github.com/LABORA-UFG/omf6-testbed) project to automatically insert a list of vlans in Inventory. To insert vlans starting with 100 until 200, you can run:
ruby post_vlans.rb -d <island-domain> -o POST -v 100:200 -c /root/omf_sfa/bin/conf.yaml.

To manually insert a VLAN, you have to send a POST to https://<broker-address>:8001/resources/vlans passing a json with the following structure in the body request. Please, use the same value in "number", "name" and at the end of "urn".

```json
 {
  "urn": "urn:publicid:IDN+fibre.ufg.br+vlan+102",
  "number":"102",
  "name":"102"
 }
```

## Openflow Switches, Interfaces and Links
Before inserting Openflow Switches, Interfaces and Links, make sure the /root/omf_sfa/bin/conf.yaml is properly configured. Change the values inside "<" and  ">" with the island specific values.

```
:auth:
  :entity_cert: /root/.omf/user_cert.pem
  :entity_key: /root/.omf/user_cert.pkey
:rest:
  :server: <broker-address>
  :port: 8001
  :domain: <domain>
  :ch_key: /root/.omf/ch_key.key
:amqp:
  :server: <rabbitmq-server-address>
  :username: <user>
  :password: <password>
  :topic: am_controller
  :op_mode: <development|production>
:update_topology_args:
  :flowvisor_topic: "<flowvisor-topic-name>"
  :manual_links_path: "./manual_links.txt"
```

### NOC Island
You can use the script /root/omf_sfa/bin/update_topology_noc.rb to automatically get links from Flowvisor and insert the Openflow Switches, Interfaces and Links in the inventory. To run the script use the following command:

`/root/omf_sfa/bin/update_topology_noc.rb -c /root/omf_sfa/bin/conf.yaml`.

### Other Islands
You can use the script bin/update_topology.rb to automatically get links from Flowvisor and insert the Openflow Switches, Interfaces and Links in the inventory. Flowvisor does not return the link to nodes, so you have to put this links in the /root/omf_sfa/bin/manual_links.txt file before running the script, using the following structure.

`<node-urn>::<interface>|urn:publicid:IDN+<island-domain>+openflow_switch+<switch-name>::<port>`

In UFBA, for example, there is a link between port 3 of switch with datapath-id 00:00:0c:c4:7a:5e:95:65 and the Xen Server br_exp1 interface. To insert this link, you have to put the following line in /root/omf_sfa/bin/manual_links.txt file.

`urn:publicid:IDN+fibre.ufba.br+node+xen::br_exp1|urn:publicid:IDN+fibre.ufba.br+openflow_switch+fv_of_switch_00_00_0c_c4_7a_5e_95_65::3`

In this line, 
* Xen Server urn takes place of <node-urn>; 
* br_exp1 takes place of <interface>;
* fibre.ufba.br replaces <island-domain>;
* Switch datapath-id is used to create the switch name, following the pattern fv_of_switch_<datapath-id with underscores instead of : to separte the datapath-id parts>
* Port 3 replaces <port>

After configure /root/omf_sfa/bin/manual_links.txt file, run the update_topology.rb with the following command:

`/root/omf_sfa/bin/update_topology.rb -c /root/omf_sfa/bin/conf.yaml`.

