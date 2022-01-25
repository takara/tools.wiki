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
node api_disk {
}
}
node source {
}
}
actor user
user -d-> nginx : http(s)
nginx --> php_fpm
source -u-> nginx_disk : mount
source -u-> api_disk : mount
nginx_disk -r-> nginx : 読込
api_disk -r-> php_fpm : 読込
@enduml
```