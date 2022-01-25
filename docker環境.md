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
user -> nginx : http
nginx --> php_fpm
@enduml
```