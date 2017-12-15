## **URL**

http://localhost:9000/sendEmail

## **HEADER**

Content-Type application/json

## **METHOD**

POST

## **REQUEST PAYLOAD**

{
	"toEmailId": "santoshpradhan.sp@gmail.com",
	"userName": "Santosh",
	"subject": "Regarding query",
	"textBody": "Your request processed successfully...."
}


## **SUCCESS RESPONSE**

{
    "status": true,
    "desc": "Email sent successfully"
}


## **FAILURE RESPONSE**
{
    "status": false,
    "desc": "Email not sent"
}