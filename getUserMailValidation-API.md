**## ## **URL****

http://localhost:9000/getUserMailValidation/ss@ss.sss

**## HEADER**

Content-Type application/json

**## METHOD**

GET

## **SUCCESS RESPONSE**

{
    "status": true,
    "desc": "Email Id is already registered. Try with some other emailID"
}

**## FAILURE RESPONSE**

{
    "status": false,
    "desc": "Email Id validated successfully"
}