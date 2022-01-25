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
node source {
}
}
user -> nginx : http
nginx --> php_fpm
source -> web : mount
source -> api : mount
@enduml
```