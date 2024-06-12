## About Database
Database running on OCI Autonomous Database
### Database initially made by Oracle
```mermaid
erDiagram
todoitem{
number id PK
varchar description
timestamp creation_ts
number done
}
```

### Database changed by team project
```mermaid
erDiagram

tareas {
number tarea_id PK
varchar nombre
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
varchar telegram_username
}

equipos{
number equipo_id PK
varchar nombre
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