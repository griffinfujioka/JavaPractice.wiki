**Disclaimer:** This document is being used for design purposes and does not reflect actual functionality. 

# Users
## API Details
* Host: www.gpf.red
* Protocol: _____? 

## Update a profile 
i.e., curl -X POST https://www.gpf.red/profile --data '{"age_filter_min": 24, "gender" : 0, "age_filter_max": 30, "distance_filter": 25} 

## Report a user 
i.e., curl -X POST 'https://www.gpf.red/report/{id} --data {"cause": cause_id}' 

## Message sending
Send a message to a match; return a 500 if you try to message someone who isn't a match 
i.e., curl 'https://www.gpf.red.com/user/matches/{id} --data '{"message": "your message here"}'

## Updating your location
i.e., curl 'https://www.gpf.red/user/ping --data '{"lat": latitude, "lon": longitude}'

## To 'like' or 'pass' a User
i.e., curl https://www.gpf.red/{like|pass}/{id} 

responds with 

{ match : match_result } 

where match_result is true if they like you and false if they haven't or don't like you.

## Fetch a list of all users in JSON format 
`http://www.gpf.red/fbusers` -- FALSE. not actually working in prod, but http://localhost:8080/fish/fbusers works. I'm still working on this. 