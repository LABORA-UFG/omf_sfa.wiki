# Database creation
By default, the OMF SFA Broker is capable of working with SQLite or PostgreSQL. To create the database you have to choose in Brokers configuration file (/root/omf_sfa/etc/omf-sfa/omf-sfa-am.yaml) which SGBD you want to use in the session "database info". We advise you to use PostgreSQL in prodution environments.

    # database info
    # database: sqlite://inventory.db # uncoment this option to use SQLite
    # database: postgres://<user>:<password>@<address>/inventory # uncoment this option to use PostegreSQL

After choose the SGBD you have to create the inventory database. To automatically create it in PostgreSQL you can use the option "22. Create Inventory DB in PostresSQL" of the [omf6-testbed](https://github.com/LABORA-UFG/omf6-testbed) installer script. If you want to create the database without using the installer script, you can go to /root/omf_sfa folder and type `rake -I lib db:migrate`.

# Insert resources in Inventory database
After create the Inventory database, you can insert the resources in it using the Brokers REST API. Next, we will describe the steps you need to follow to insert the resources of a default Fibre Island.

## Xen Server
```json
{
    "name": "omf.ufg.xen",
    "hostname": "xen-fg",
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
        "role": "experimental",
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
        "role": "experimental",
        "mac": "90:e2:ba:54:50:c1"
      },
      {
        "name": "br_nf3",
        "role": "experimental",
        "mac": "90:e2:ba:54:50:c0"
      }
    ]
  }
```