Welcome to the audit-review-tool wiki!
Welcome to the inv-audit-ui wiki!
# DevIT Audit Review Application
### 07.01.2019

## James Evans
### IBM: DevIT 

## Overview
This application will assist with checking the DevIT managed physical hardware and data integrity of that hardware in the CEP inventory database tables.

## Goals
1. Ensure all physical assets in our 6 data centres are accurately captured in the DevIT CEP
2. Identify and perform a deeper dive on legacy systems including evaluating whether it can be scrapped/consolidated

## Features
### Site Menu Select
* View complete or incomplete audit tests per site
* Select incomplete audit tests to then edit them
### Forward Check
* Confirm system exists in CEP
* Peer reviewer will pick systems at random from within racks and validate the serial number is present in CEP
* Target 2-4 systems in >50% racks in data centre
* Confirm data completeness in CEP
* Peer reviewer will confirm that the key fields are populated in CEP for selected system (includes but not limited to): Hostname, IP Address, System Owner, Development Contact, Room, Grid, System Status, Is Accessible?, IP Online Status.
* SSH connection
* If DevIT managed, peer reviewer will connect to system via SSH to ensure SSH process for DevIT systems is being well executed.
* Legacy deep dive
* If system is considered legacy, local team to provide plan (including prerequisites) to scrap/consolidate the system or business justification to retain
### Reverse Check
* Reverse data integrity check
* Approximately 100 records in CEP will be chosen at random by the peer reviewer. The local team must take the reviewer to those systems to confirm CEP data matches the reality in the data center. If DevIT managed, SSH connection will be tested.
### Reporting

