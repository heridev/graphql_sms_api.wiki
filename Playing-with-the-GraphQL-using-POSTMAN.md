# How to use POSTMAN to consume the GraphQL endpoint

## POSTMAN basic configuration details
```
Method: POST
URL: http://localhost:3000/graphql
Body: select GraphQL and put your queries/mutations
```

## Get all SMS notifications 
```graphql
query {
    smsNotifications{
        id
        smsContent
        user {
            email
            name
        }
    }
}
```
![image](https://github.com/heridev/graphql_sms_api/assets/1863670/78e9a297-d46f-4bf1-8446-9514ee0c1a05)

## Get specific SMS notifications
```graphql
{
    smsNotification(uniqueId: "09d05dd5-b680-4b11-9331-771bffde89ea") {
        id
        smsContent
        user {
            email
            name
        }
    }
}
```

## Create a new SMS notification
```graphql
mutation createSmsNotificationMutation ($smsContent: String!, $smsNumber: String!) {
  createSmsNotification(input: { smsContent: $smsContent, smsNumber: $smsNumber}) {
    smsNotification {
      uniqueId
      id
      smsContent
      smsNumber
    }
    errors
  }
}
```
And variables examples:
```json
{
    "smsContent": "talking with a friend",
    "smsNumber": "+523121238888"
}
```

Those are just some examples but probably I'll be adding some documentation to the endpoint at some point
