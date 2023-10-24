# Assign Static IPs  to triage

1. Assign a static IP to Alice

# AD 

1. Manage >  Add roles and features > Select FS01 as the server > Server roles `DHCP Server` > default > Confirm instillation selection `check restart if necessary ` > Install

![image](https://github.com/InaFricke/SYS-255/assets/112408740/a0461c02-1c13-44da-bf45-ebdaaa914004)

2. Complete Post Install config wizard

3. default Authorization `INA\ina.fricke-adm`

4. Right click on FS01 and select `Windows Power Shell`

<img width="552" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/5e28a4d3-39a5-4780-871a-22620366f988">

5. `SetIPInterfaces`

# Installing roles and features

(do general if not specified)

In DHCP right click `fs01`

New roles and features

You do not want roles just features, put the tools on AD.

<img width="588" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/472b0561-2df2-4b7b-b74d-2baedbd6310d">

DHCP server tools

<img width="731" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/77409b1c-0d06-463d-b218-8c354db041e1">


<img width="207" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/3a70b9ee-1a5a-4f78-8634-34f21ccd7dbe">

# DHCP configuration settings.

1. 
<img width="257" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/b177604e-6736-4b1f-ba3b-24914042ff1a">

2. Defaults (here lease time can be adjusted)

3. Configure DHCP options Select yes and configure them now

<img width="258" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/d5091bb7-80ce-406a-bd40-8214aa890e17">

4. Enter the IP of the router `10.0.5.2`unser Router (default gateway)

5. Enter the DNS server address (10.0.5.6)

I messed this up. and entered FSO1's address again instead.
<img width="259" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/07c9213b-0261-40b0-8a1d-b414c3643b34">

Defaults on everything else

Helpful youtube:

https://www.youtube.com/watch?v=fUK6d3s1Im4

Fix to my mistake: 

https://docs.commscope.com/bundle/zd-10.4-userguide/page/GUID-E32DD5F6-961B-41B9-9401-F04C617B3DDA.html#:~:text=Right%2Dclick%20Scope%20Options%2C%20and,Scope%20Options%20dialog%20box%20appears.&text=In%20the%20IP%20address%20box,add%20the%20other%20DNS%20servers.

# Screenshots of configs from WKS
<img width="181" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/777a25c7-253d-41f4-bf3b-dca085a6e918">
