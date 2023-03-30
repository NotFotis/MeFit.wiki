
***
# Base URL

https://mefit-production.up.railway.app/api/v1
Reference
The MeFit API is organized around REST. Our API has easy to understand and predicitible resource-oriented URLs, accepts request bodies, returns JSON-encoded responses, and uses standard HTTPS response codes, authentication and verbs.

***


# Endpoints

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

# How to use
## GET
endpoint is the location after API_URL. Meaning, if you want to get a profile with the ID 1 you would type "profile/1" as your endpoint.

const get = async (endpoint) => {
    try {
        // Url to GET from API with a response
        const response = await fetch(`${API_URL}/${endpoint}`);

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not fetch ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
}
## POST
object is the data you wish to send to the database. For example an Exercise.
endpoint is the location after API_URL.
So, if you want to create an exercise you would type "exercise" as your endpoint and pass in the exercise object as the data you want to create.

const post = async (object, endpoint) => {
    try {
        // Url to POST to API with a response
        const response = await fetch(`${API_URL}/${endpoint}`, {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "Authorization": 'Bearer ' + keycloak.token
            },
            body: JSON.stringify({
                ...object,
            }),
        });

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not POST ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
}
PATCH
id is the data objects identification token in the database. This must match the object you wish to modify.
object is the data you wish to send to the database. For example an Exercise.
endpoint is the location after API_URL.
Thus, if you want to update an exercise you would type (for example) 1 as the ID, the exercise object you modified & "exercise" as your endpoint.

const patch = async (id, object, endpoint) => {
    try {
        // Url to PATCH in API by ID with a response
        const response = await fetch(`${API_URL}/${endpoint}/${id}`, {
            method: "PATCH",
            headers: {
                "Content-Type": "application/json",
                "Authorization": 'Bearer ' + keycloak.token
            },
            body: JSON.stringify({
                ...object,
            }),
        });

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not PATCH ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
};
DELETE
id is the data objects identification token in the database. This must match the object you wish to delete.
endpoint is the location after API_URL.
Thus, if you want to delete an exercise you would type (for example) 1 as the ID & "exercise" as your endpoint.

const delete = async (id, endpoint) => {
    try {
        // Url to DELETE from API by ID with a response
        const response = await fetch(`${API_URL}/${endpoint}/${id}`, {
            method: "DELETE",
        });

        // If you do not get a 200 response back from the API
        if(!response.ok) {
            // error message
            return new Error(`Could not DELETE ${endpoint}.`);
        }

        // Extract data from response
        const data = await response.json();

        // on success
        return [null, data];
    } catch(error) {
        // on failure
        return [error.message, null];
    }
}