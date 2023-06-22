## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```
### Get the Current User

Returns the information about the user that is currently logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "username": "johnSmith",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secretPassword"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First name is required",
        "lastName": "Last name is required"
      }
    }
    ```

## Turing Machines

### Get all public Turing machines

Returns all the Turing machines with a public attribute of true. 

* Require Authentication: true
* Require Authorization: false
* Request
  * Method: GET
  * URL: /api/turing-machines/public
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Turing_Machines":[
        {
          "id": 1,
          "ownerId": null,
          "collaboratorId": null,
          "name": "print one zero",
          "notes": "prints a single '0' and then halts",
          "public": true,
          "initTape": "",
          "tape": null,
          "alphabet": "0",
          "blankSymbol": "#",
          "states": "q0|q1|qh",
          "initState": "q0",
          "currentState": null,
          "haltingState": "qh",
          "headPos": null,
        },
        {
          "id": 2,
          "ownerId": null,
          "collaboratorId": null,
          "name": "binary inverter",
          "notes": "flip all the bits in a binary input string from 0 to 1 and vice versa",
          "public": true,
          "initTape": "10001100101001",
          "tape": null,
          "alphabet": "01",
          "blankSymbol": "#",
          "states": "flip|rewind|qh",
          "initState": "flip",
          "currentState": null,
          "haltingState": "qh",
          "headPos": null,
        }
      ]
    }
    ```

### Get all Turing Machines owned by a user by userId

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/turing-machines/public
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Turing_Machines":[
        {
          "id": 3,
          "ownerId": 1,
          "collaboratorId": null,
          "name": "mod2",
          "notes": "Scans a binary number from left to right. Halts scanning either a zero or a one on an otherwise blank tape depending on whether the number is even or odd, respectively. If the tape is initially blank the machine will print a zero and halt.",
          "public": false,
          "initTape": "10001100101001",
          "tape": null,
          "alphabet": "01",
          "blankSymbol": "#",
          "states": "LastDig0|LastDig1|qh",
          "initState": "LastDig0",
          "currentState": null,
          "haltingState": "qh",
          "headPos": null,
        },
        {
          "id": 4,
          "ownerId": 1,
          "collaboratorId": null,
          "name": "Zero function",
          "notes": "erases the tape and prints 0",
          "public": false,
          "initTape": "10001100101001",
          "tape": null,
          "alphabet": "01",
          "blankSymbol": "#",
          "states": "erase|print|qh",
          "initState": "erase",
          "currentState": null,
          "haltingState": "qh",
          "headPos": null,
        }
      ]
    }
    ```

### Get a Turing Machine by machineId

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/turing-machines/{machineId}
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 3,
      "ownerId": 1,
      "collaboratorId": null,
      "name": "mod2",
      "notes": "Scans a binary number from left to right. Halts scanning either a zero or a one on an otherwise blank tape depending on whether the number is even or odd, respectively. If the tape is initially blank the machine will print a zero and halt.",
      "public": false,
      "initTape": "10001100101001",
      "tape": null,
      "alphabet": "01",
      "blankSymbol": "#",
      "states": "LastDig0|LastDig1|qh",
      "initState": "LastDig0",
      "currentState": null,
      "haltingState": "qh",
      "headPos": null,
      "Machine_Instructions":[
        {
          "id": 7,
          "machineId": 3,
          "currentState": "LastDig0",
          "scannedSymbol": "0",
          "nextState": "LastDig0",
          "printSymbol": "#",
          "headMove": 1,
        },
        {
          "id": 8,
          "machineId": 3,
          "currentState": "LastDig0",
          "scannedSymbol": "1",
          "nextState": "LastDig1",
          "printSymbol": "#",
          "headMove": 1,
        },
        {
          "id": 9,
          "machineId": 3,
          "currentState": "LastDig1",
          "scannedSymbol": "0",
          "nextState": "LastDig0",
          "printSymbol": "#",
          "headMove": 1,
        },
        {
          "id": 10,
          "machineId": 3,
          "currentState": "LastDig1",
          "scannedSymbol": "1",
          "nextState": "LastDig1",
          "printSymbol": "#",
          "headMove": 1,
        },
        {
          "id": 11,
          "machineId": 3,
          "currentState": "LastDig0",
          "scannedSymbol": "#",
          "nextState": "qh",
          "printSymbol": "0",
          "headMove": 0,
        },
        {
          "id": 12,
          "machineId": 3,
          "currentState": "LastDig1",
          "scannedSymbol": "#",
          "nextState": "qh",
          "printSymbol": "1",
          "headMove": 0,
        },
      ],
    }
    ```

### Create a Turing Machine

### Update a Turing Machine

### Delete a Turing Machine

## Machine Instructions

### Get all instructions for a Turing Machine by turingMachineId

Returns all the machine instructions associated with a particular Turing machine

* Require Authentication: true
* Require Authorization: false
* Request
  * Method: GET
  * URL: /api/turing-machines/{machine_id}/machineInstructions
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Machine_Instructions":[
        {
          "id": 1,
          "machineId": 2,
          "currentState": "flip",
          "scannedSymbol": "0",
          "nextState": "flip",
          "printSymbol": "1",
          "headMove": 1,
        },
        {
          "id": 2,
          "machineId": 2,
          "currentState": "flip",
          "scannedSymbol": "1",
          "nextState": "flip",
          "printSymbol": "0",
          "headMove": 1,
        },
        {
          "id": 3,
          "machineId": 2,
          "currentState": "flip",
          "scannedSymbol": "#",
          "nextState": "rewind",
          "printSymbol": "#",
          "headMove": -1,
        },
        {
          "id": 4,
          "machineId": 2,
          "currentState": "rewind",
          "scannedSymbol": "0",
          "nextState": "rewind",
          "printSymbol": "0",
          "headMove": -1,
        },
        {
          "id": 5,
          "machineId": 2,
          "currentState": "rewind",
          "scannedSymbol": "1",
          "nextState": "rewind",
          "printSymbol": "1",
          "headMove": -1,
        },
        {
          "id": 6,
          "machineId": 2,
          "currentState": "rewind",
          "scannedSymbol": "#",
          "nextState": "qh",
          "printSymbol": "#",
          "headMove": 1,
        },
      ]
    }
    ```

### Create new machine instruction

### Update machine instruction

### Delete Machine Instruction