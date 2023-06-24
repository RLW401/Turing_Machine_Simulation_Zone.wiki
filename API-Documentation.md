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
* Require Authorization: userId must belong to the current user or to a user that has added the current user as a collaborator. 
* Request
  * Method: GET
  * URL: /api/turing-machines/by-user/{userId}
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
          "notes": "erases the tape and prints 0. This implementation uses three internal states: erase, print, and the halting state, qh. Can you see how to implement the same function using only two internal states?",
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

### Create a Turing machine

Creates and returns a new Turing machine.

* Require Authentication: true
* Require Authorization: false
* Request
  * Method: POST
  * URL: /api/turing-machines
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "ownerId": 1,
      "name": "Zero function",
      "notes": "erases the tape and prints 0. This implementation uses three internal states: erase, print, and the halting state, qh. Can you see how to implement the same function using only two internal states?",      
      "initTape": "10001100101001",
      "alphabet": "01",
      "blankSymbol": "#",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 4,
      "ownerId": 1,
      "name": "Zero function",
      "notes": "erases the tape and prints 0. This implementation uses three internal states: erase, print, and the halting state, qh. Can you see how to implement the same function using only two internal states?",      "public": false,
      "initTape": "10001100101001",
      "alphabet": "01",
      "blankSymbol": "#",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "ownerId": "owner not found",
        "name": "name must be at least two characters long",
        "initTape": "all tape symbols must be either elements of the alphabet or the chosen blank symbol",
        "alphabet": "alphabet cannot be empty and cannot include the chosen blank symbol",
        "blankSymbol": "blank symbol must be one of the following: '#', ' ', '0'",
      }
    }
    ```

### Update a Turing Machine

Updates and returns an existing Turing machine.

* Require Authentication: true
* Require Authorization: Current user must own Turing machine or have been granted collaboration access by the owner. 
* Request
  * Method: PUT
  * URL: /api/turing-machines/{machineId}
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "collaboratorId": 2,
      "name": "Zero function",
      "notes": "erases the tape and prints 0. This implementation uses three internal states: erase, print, and the halting state, qh. Can you see how to implement the same function using only two internal states?",      
      "initTape": "10001100101001",
      "tape": "0"
      "alphabet": "01",
      "blankSymbol": "#",
      "states": "erase|print|qh",
      "initState": "erase",
      "currentState": "qh",
      "haltingState": "qh",
      "headPos": 0,    
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 4,
      "ownerId": 1,
      "collaboratorId": 2,
      "name": "Zero function",
      "notes": "erases the tape and prints 0. This implementation uses three internal states: erase, print, and the halting state, qh. Can you see how to implement the same function using only two internal states?",      
      "initTape": "10001100101001",
      "tape": "0"
      "alphabet": "01",
      "blankSymbol": "#",
      "states": "erase|print|qh",
      "initState": "erase",
      "currentState": "qh",
      "haltingState": "qh",
      "headPos": 0,    
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "ownerId": "owner not found",
        "name": "name must be at least two characters long",
        "initTape": "all tape symbols must be either elements of the alphabet or the chosen blank symbol",
        "alphabet": "alphabet cannot be empty and cannot include the chosen blank symbol",
        "blankSymbol": "blank symbol must be one of the following: '#', ' ', '0'",
        "states": "must have at least one state",
        "initState": "initial state must be specified",
        "currentState": "current state must be a member of the set of states",
        "haltingState": "halting state must be a member of the set of states and cannot be the initial state",
        "headPos": "head position must be an integer between 0 and (length of current tape - 1)",
      }
    }
    ```

* Error response: Couldn't find a Turing machine with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Turing machine couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Turing Machine

Deletes an existing Turing machine.

* Require Authentication: true
* Require proper authorization: Turing machine must be owned by current user
* Request
  * Method: DELETE
  * URL: /api/turing-machines/{machineId}
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Turing machine with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Turing machine couldn't be found",
      "statusCode": 404
    }
    ```

## Machine Instructions

### Get all instructions for a Turing Machine by turingMachineId

Returns all the machine instructions associated with a particular Turing machine

* Require Authentication: true
* Require Authorization: true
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

### Create machine instruction

Creates and returns a new line of Turing machine instructions.

* Require Authentication: true
* Require Authorization: User must either own the Turing machine to which the instruction will be added, or else have been added as a collaborator by the owner of that machine. 
* Request
  * Method: POST
  * URL: /api/turing-machines/{machineId}/machine-instructions
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "machineId": 2,
      "currentState": "flip",
      "scannedSymbol": "0",
      "nextState": "flip",
      "printSymbol": "1",
      "headMove": 1,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "machineId": 2,
      "currentState": "flip",
      "scannedSymbol": "0",
      "nextState": "flip",
      "printSymbol": "1",
      "headMove": 1,
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "currentState": "current state must be at least two characters long",
        "scannedSymbol": "scanned symbol must be exactly one character",
        "nextState": "next state must be at least two characters long",
        "printSymbol": "print symbol must be exactly one character",
        "headMove": "head move must be an integer from -1 to 1",
      }
    }
    ```

### Update machine instruction

Edits and returns a line of Turing machine instructions.

* Require Authentication: true
* Require Authorization: Current user must either own the Turing machine to which the instruction will be added, or else have been added as a collaborator by the owner of that machine. 
* Request
  * Method: PUT
  * URL: /api/machine-instructions/{instructionId}
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "machineId": 2,
      "currentState": "flip",
      "scannedSymbol": "0",
      "nextState": "flip",
      "printSymbol": "1",
      "headMove": 1,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "machineId": 2,
      "currentState": "flip",
      "scannedSymbol": "0",
      "nextState": "flip",
      "printSymbol": "1",
      "headMove": 1,
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "currentState": "current state must be at least two characters long",
        "scannedSymbol": "scanned symbol must be exactly one character",
        "nextState": "next state must be at least two characters long",
        "printSymbol": "print symbol must be exactly one character",
        "headMove": "head move must be an integer from -1 to 1",
      }
    }
    ```

### Delete Machine Instruction

Deletes an existing line of Turing machine instructions.

* Require Authentication: true
* Require proper authorization: Current user must either own the Turing machine from which the instruction will be deleted, or else have been added as a collaborator by the owner of that machine. 
* Request
  * Method: DELETE
  * URL: /api/machine-instructions/{instructionId}
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a machine instruction with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "machine instruction couldn't be found",
      "statusCode": 404
    }
    ```