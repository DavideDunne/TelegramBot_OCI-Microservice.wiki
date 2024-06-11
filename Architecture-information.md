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

tarea {
number id PK
varchar nombre
varchar descripcion
number id_usuario FK
bool completado
}

usuario{
number id PK
varchar nombre1
varchar nombre2 "NULLABLE"
varchar apellido1
varchar apellido2 "NULLABLE"
bool is_manager
varchar telegram_username
}

equipo{
number id PK
varchar nombre
number id_manager FK
}

equipo_usuario{
number id_team FK
number id_user FK
}

tarea }o--||usuario:has
equipo||--||usuario:has
equipo_usuario||--||usuario:has
equipo_usuario}o--||equipo:has
```