# Lab 01 | Environment Setup

### Helpful links

URL for Remote Access to get on Champlain Network: https://viewportal.champlain.edu/
URL for vSphere once on Champlain Network:  [https://vcenter02.cyber.local](https://vcenter01.cyber.local/)

<img width="645" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/f9c4ccba-d5db-4c29-b3d4-8c497d040703">

I had to go in and add a second network adapter. 

Use the downward-facing carrot to change the order if necessary.

## Assign interfaces


MAC addresses of the FW01’s network interfaces

WAN MAC: 00:50:56:a1:55:01

LAN MAC: 00:50:56:a1:db:df


<img width="285" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/67434cde-9c48-4460-a141-2cf84015fcce">

## Set interface IP address

WAN IP assigned: 10.0.17.103

LAN IP: 10.0.5.2


<img width="391" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/476ae59a-b165-4aaa-8932-b463f660deeb">

## Assing Admin

Use windows GUI to create a user and give it admin privileges

admin

ina.fricke
H****S**11

## Commands

whoami

ping -n 1 google.com

<img width="353" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/445bfd1a-ff5e-49a0-9c18-71bd63521730">


ipconfig/all

<img width="467" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/caf6c424-3c60-4742-92a1-33a6e90fd788">

## Issues

When I tried to ping there was no outgoing traffic. 

I tried setting the interface for WAN agian and did th eupstream gateway correctly and the ping worked.

