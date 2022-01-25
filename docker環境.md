```
@startuml
package docker {
node web {
node nginx {
}
node ssh {
}
node /var/www {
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
source -> "/var/www" : mount
source -> api : mount
@enduml
```