# API Documentation

The Task RESTful application provides API resources that enable you to: 
* Create a new task (POST).
* View all already existing tasks (GET).
* View an existing task (GET).
* Update the status of an existing task (PATCH).
* Replace an existing task (PUT).
* Delete an existing task (DELETE).

## Getting started guide

The API returns request responses in JSON format. When an API request returns an error, it is sent in the JSON response as an error key.

A sample task is already provided in the database with status set to CANCELLED.  This can be viewed via the /tasks endpoint (GET).

To create a new task, use the /tasks plus JSON content endpoint (POST).


***


## POST: Create a task
`http://localhost:8080/tasks`

Include a task object in the request body that contains the following required properties:
1. Title
1. Description (optional field)
1. Status
1. Due date/time
### Body 
Raw (json)
    { 
      "title": "New Test Data", 
      "description": "Report needs to be ready for review by Thursday.", 
      "status": "NOT_STARTED", 
      "dueDate": "2027-01-01T18:11:35.522786900" 
    }
### Example
#### Request
    curl -X POST localhost:8080/tasks -H "Content-type:application/json" -d "{\"title\": \"New Test Data\", \"description\": \"Report needs to be ready for review by Thursday.\", \"status\": \"NOT_STARTED\", \"dueDate\": \"2027-01-01T18:11:35.522786900\" }"
#### Response (200 OK)    
    {"id":2,"title":"New Test Data","description":"Report needs to be ready for review by Thursday.","status":"NOT_STARTED","dueDate":"2027-01-01T18:11:35.5227869"}



## GET: View all tasks
`http://localhost:8080/tasks`
### Example
#### Request
    curl -v localhost:8080/tasks
#### Response (200 OK)    
    [
     {
      "id":1,
      "title":"Demo Test Data",
      "description":"Notice of change in representation.  Change the solicitor details.",
      "status":"CANCELLED",
      "dueDate":"2025-08-14T20:32:42.896155"
     },
     {
      "id":2,
      "title":"New Test Data",
      "description":"Report needs to be ready for review by Thursday.",
      "status":"NOT_STARTED",
      "dueDate":"2027-01-01T18:11:35.522787"
     }
    ]


## GET: View a single task
`http://localhost:8080/tasks/{{taskId}}`
### Example
#### Request
    curl -v localhost:8080/tasks/1
#### Response (200 OK)    
    {"id":1,"title":"Demo Test Data","description":"Notice of change in representation.  Change the solicitor details.","status":"CANCELLED","dueDate":"2025-08-14T20:32:42.896155"}


## PATCH: update task status
`http://localhost:8080/tasks/{{taskId}}/{{status}}`
### Example
#### Request
    curl -X PATCH localhost:8080/tasks/1/IN_PROGRESS
#### Response (200 OK)
    {
     "id":1,
     "title":"Demo Test Data",
     "description":"Notice of change in representation.  Change the solicitor details.",
     "status":"IN_PROGRESS",
     "dueDate":"2025-08-14T20:32:42.896155"
    }



## PUT: Update a task
`http://localhost:8080/tasks/{{taskId}}`

Include a task object in the request body that contains the following required properties:
1. Title (optional)
1. Description (optional)
1. Status (optional)
1. Due date/time (optional)
### Body 
Raw (json)
    { 
      "title": "Updated Test Data", 
      "description": "Prefer Thursday, but Friday is acceptable", 
      "status": "IN_PROGRESS", 
      "dueDate": "2027-01-01T18:11:35.522786900" 
    }
### Example
#### Request
    curl -X PUT localhost:8080/tasks/1 -H "Content-type:application/json" -d "{\"title\": \"Updated Test Data\", \"description\": \"Prefer Thursday, but Friday is acceptable\", \"status\": \"IN_PROGRESS\", \"dueDate\": \"2027-01-01T18:11:35.522786900\" }"
#### Response (200 OK)    
    {
     "id":1,
     "title": "Updated Test Data", 
     "description": "Prefer Thursday, but Friday is acceptable", 
     "status": "IN_PROGRESS", 
     "dueDate": "2027-01-01T18:11:35.522786900" 
    }



## DELETE: Delete a task
`http://localhost:8080/tasks/{{taskId}}`
### Example
#### Request
    curl -X DELETE localhost:8080/tasks/1
#### Response 
`(200 OK)`
