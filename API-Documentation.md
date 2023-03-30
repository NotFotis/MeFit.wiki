
***
## Base URL

https://mefit-production.up.railway.app/api/v1
Reference
The MeFit API is organized around REST. Our API has easy to understand and predicitible resource-oriented URLs, accepts request bodies, returns JSON-encoded responses, and uses standard HTTPS response codes, authentication and verbs.

***


## Endpoints

General
Header method: GET
https://mefit-production.up.railway.app/api/v1/{data}
Replace data with profile, goal, program, workout, exercise

By ID
Header method: GET | POST | PATCH | DELETE
https://mefit-production.up.railway.app/api/v1/{data}/{id}
Replace data with profile, goal, program, workout, exercise and id with the corresponding id

GET Profile data
Replace {id} with your numerical id value .
Header method: GET
https://mefit-production.up.railway.app/api/v1/profile/{id}/goal

GET Goal data
Replace {id} with your numerical id value 
Header method: GET
https://mefit-production.up.railway.app/api/v1/goal/{id}/{program}||{profile}

GET Program data
Replace {id} with your numerical id value 
Header method: GET
https://mefit-production.up.railway.app/api/v1/goal/{id}/{workout}||{goal}

GET Workout data
Replace {id} with your numerical id value 
Header method: GET
https://mefit-production.up.railway.app/api/v1/goal/{id}/{exercise}||{program}  
***

***

***
