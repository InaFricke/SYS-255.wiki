### Check to make sure all machines are on the same time zone

### FS01 Requirements

● hostname = FS01-ina

● Domain = inadomain.local (FQDN = fs01-ina.inadomain.local)

● IP = 10.0.5.8

● Gateway & DNS IP’s

● Join the server to your AD domain, after new OS is configured as previous OS’s

● Connect to new server from ad02 using RSAT and add the File Services Role

● Create a security group

### Steps

1. Set network adapter to LAN-ina.fricke

2. Power on

3. Set local admin PW: 32Railroad

### Network Settings (IP)

1. set a static IP because it is an important service

2. `sconfig`

