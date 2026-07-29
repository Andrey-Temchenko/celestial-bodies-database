# Celestial Bodies Database

PostgreSQL database project created as part of the freeCodeCamp Relational Database Certification.

## Project Overview

This project demonstrates relational database design using PostgreSQL.

The database contains information about:

- Galaxies
- Stars
- Planets
- Moons
- Comets

## Database Concepts Practiced

- Creating databases and tables
- Primary keys
- Foreign keys
- Auto-incrementing IDs
- Unique constraints
- NOT NULL constraints
- Data types:
  - VARCHAR
  - INT
  - NUMERIC
  - BOOLEAN
  - TEXT
- One-to-many relationships
- Database backup using pg_dump

## Restore Database

```bash
psql -U postgres < universe.sql
```

## Source

freeCodeCamp Relational Database Certification
