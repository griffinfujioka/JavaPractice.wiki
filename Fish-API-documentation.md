**Disclaimer: ** This document is being used for design purposes and does not reflect actual functionality. 
# Users
## API Details
* Host: www.gpf.red
* Protocol: _____? 

## Update a profile 
i.e., curl -X POST https://www.gpf.red/profile --data '{"age_filter_min": 24, "gender" : 0, "age_filter_max": 30, "distance_filter": 25} 

## Fetch a list of all users in JSON format 
`http://www.gpf.red/fbusers` -- FALSE. not actually working in prod, but http://localhost:8080/fish/fbusers works. I'm still working on this. 