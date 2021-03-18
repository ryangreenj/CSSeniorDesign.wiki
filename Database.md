## How to log into Database 
```mongo --username "<username>" --password --authenticationDatabase admin```

## Create admin user
```
use admin
db.createUser({user: "<username>",pwd: "<password>", roles:[{ role: "readWrite", db: "<data_base_name>" }]})```

<TODO - add database setup>