# Lab6
Answer the following questions with your submission to Brightspace (as text submission): 1. Define each HTTP Status Code that you used in this project and explain what each code
•	Status code 200[Ok]
    The request has been successful, and the server returns data requested.
    Whether retrieving a list of students or a specific student, 200 response means operations was successful.
•	Status code 201[Created]:
    A 201-status code means that a new resource has been created, for example when adding a new student using post action, a 201-status response means it has been successfully added.
•	Status code 204[No Content]:
    Request has been fully processed but there is no data to return. often used for DELETE actions, showing that 
•	Status code 400[Bad Request)]:
    Server cannot or will not process the request due to a client error. This status is returned when the request are invalid or missing parameters.
•	Status code 500 [Interna Server Error]:
    Sever encountered error while processing the request. Status code indicates there was an un-expected internal error on server while handling request.


 Does the service you created in this assignment conform to all REST principals? Explain why.
Summary:

The service created in this assignment partially conforms to REST principles.
It has the basic CRUD operations (Create, Read, Update, Delete) for the 'Student' resource using the appropriate HTTP methods. 
But some of the features is not there like HTTP verbs  'PATCH' for partial updates. 
Also, the service does not fully utilize HTTP status codes in all actions, and improvements can be made in returning meaningful response bodies.
For REST conformance, the service should support all standard HTTP methods, including 'PATCH', and consistently use appropriate status codes with relevant response bodies.
