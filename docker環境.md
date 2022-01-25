```
@startuml
package docker {
node web {
node nginx {
}
node ssh {
}
}
node api {
node php_fpm {
}
}
}
user ->nginx
@enduml
```