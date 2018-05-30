## Request
Method: **POST**   
Path: **/send**   
Body: 
```
{  
  "templateId": String,                 // template name to search in the templates/<strategy> directory 
  "data": Object,                       // template required data
  ?"strategies": String | Array<String> // Strategies to use
}
``` 

e.g Gmail
```
curl \
  http://0.0.0.0:13987/send \
  -v \
  -X POST \
  -H "Content-Type: application/json" \
  -d @- << EOF
{
  "templateId": "example",
  "strategies": "gmail",
  "data": {
    "from": "strigoaica@gmail.com",
    "to": "john.smith@gmail.com,jane.smith@gmail.com",
    "payload": {
      "answer": 42,
      "longAnswer": "0011010000110010"
    }
  }
}
EOF
```

e.g Facebook
```
curl \
  http://0.0.0.0:13987/send \
  -v \
  -X POST \
  -H "Content-Type: application/json" \
  -d @- << EOF
{
  "templateId": "example",
  "strategies": "facebook",
  "data": {
    "to": "666",
    "payload": {
      "name": "john.smith"
    }
  }
}
EOF
```