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
number id PK
varchar nombre
varchar descripcion
number id_usuario FK
bool isDone
}

usuarios{
number id PK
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
number team_id PK,FK
number user_id PK,FK
}

tarea }o--||usuario:has
equipo||--||usuario:has
equipo_usuario||--||usuario:has
equipo_usuario}o--||equipo:has
```