```
@startuml
package docker {
node web {
node nginx {
}
node ssh {
}
node nginx_disk {
}
}
node api {
node php_fpm {
}
}
node source {
}
}
actor user
user -left-> nginx : http
nginx --> php_fpm
source -> nginx_disk : mount
source -> api : mount
@enduml
```