## Github Copilot, Auto

Actúa como un Arquitecto de Datos Senior y experto en PostgreSQL y Prisma ORM. Tu objetivo es convertir el diagrama ERD (en formato Mermaid) que se encuentra en @file:er-diagram.md a un script de migración de Prisma, integrándolo de forma limpia con mi base de datos actual.

Tu misión es generar el nuevo diseño del schema.prisma aplicando las siguientes restricciones y buenas prácticas:

REQUISITOS TÉCNICOS ESENCIALES:

- Normalización: Analiza el ERD proporcionado. Si detectas redundancias o relaciones de muchos a muchos mal planteadas, normalízalas (creando tablas intermedias si es necesario).
- Buenas Prácticas de Prisma: Define correctamente las relaciones (`@relation`), claves primarias (`@id`), valores por defecto (`autoincrement()`, `now()`, `uuid()`), y tipos de datos nativos de PostgreSQL (ej. `@db.VarChar(X)`, `@db.Text`, etc.).
- Rendimiento (Índices): Añade índices (`@@index`) en las claves foráneas (FK) y campos que se utilizarán frecuentemente en filtros (WHERE) o búsquedas para optimizar el rendimiento en PostgreSQL. Asegura la unicidad con `@@unique` donde corresponda.
- Integración Limpia: No destruyas lo que ya existe en mi `schema.prisma` actual. Fusiona las nuevas entidades de forma que el flujo completo para operar diversas posiciones funcione sin romper las relaciones existentes.

Por favor, devuélveme:

1. El archivo `schema.prisma` completo y unificado listo para producción.
2. Una breve explicación de qué índices añadiste y por qué (justificando la buena práctica).
3. Si realizaste algún cambio de normalización sobre el ERD original, explícame la razón.
