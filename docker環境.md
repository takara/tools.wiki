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
spurce -> web : mount
spurce -> api : mount
@enduml
```