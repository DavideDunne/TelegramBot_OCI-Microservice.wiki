# Cloud architecture
![cloud-diagram1](https://user-images.githubusercontent.com/7783295/116454396-cbfb7a00-a814-11eb-8196-ba2113858e8b.png)
![cloud-diagram2](https://oracle-livelabs.github.io/developer/springboot-adb-telegram/introduction/images/architecture.png)

# About Database
Database running on OCI Autonomous Database
## Database initially made by Oracle
```mermaid
erDiagram
todoitem{
number id PK
varchar description
timestamp creation_ts
number done
}
```

## Database changed by team project
```mermaid
erDiagram

tareas {
number tarea_id PK
varchar titulo
varchar descripcion
number usuario_id FK
bool isDone
}

usuarios{
number usuario_id PK
varchar nombre1
varchar nombre2 "NULLABLE"
varchar apellido1
varchar apellido2 "NULLABLE"
bool is_manager
varchar telegram_userid
}

equipos{
number equipo_id PK
varchar nombre_equipo
number manager_id FK
}

equipo_usuario{
number team_id FK
number user_id FK
}

tareas }o--||usuarios:has
equipos||--||usuarios:has
equipo_usuario||--||usuarios:has
equipo_usuario}o--||equipos:has
```