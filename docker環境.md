
```
@startuml
'https://plantuml.com/component-diagram
' コメント

package "Some Group" {
  HTTP - [First Component]
  [Another Component]
}

node "Other Groups" {
  FTP - [Second Component]
  [First Component] --> FTP
}

cloud {
  [Example 1]
}


database "MySql" {
  folder "This is my folder" {
    [Folder 3]
  }
  frame "Foo" {
    [Frame 4]
  }
}


[Another Component] --> [Example 1]
[Example 1] --> [Folder 3]
[Folder 3] --> [Frame 4]

@enduml
```

```
@startuml
package bfxx_main {
map user_event_point {
  user_id => 99
  event_id => 2
  event_point_id => 0
  point => 0
  added_at => 0
  rank => 0
  receive_at => 0
}
}
@enduml
```