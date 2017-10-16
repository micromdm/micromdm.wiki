## Push

Trigger a push notification manually. This endpoint is mainly used for debugging. 

### **GET** - /push/{{device-udid}}

#### CURL

```sh
curl -X GET "https://dev.micromdm.io/push/564DA875-35DE-E49B-7FCF-6A8FFBE52EF7" \
-u "micromdm":"<your-api-token>"
```

#### Security

- Basic Authentication
  - **username**: micromdm
  - **password**: your-api-token


