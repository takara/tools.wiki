```
@startuml
package docker {
node web {
  node nginx1 {
  }
}
node api {
  node nginx2 {
  }
node php_fpm {
}
node api_disk {
}
}
node source {
}
}
actor user
user -d-> nginx1 : http(s)
nginx1 --> nginx2
nginx2 --> php_fpm
source -u-> nginx_disk : mount
source -u-> api_disk : mount
api_disk -r-> php_fpm : 読込
@enduml
```