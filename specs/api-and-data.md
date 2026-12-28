# Back end spec

A small API that gives the website its building and temperature data.

## Relationships

One building has many surveys. One survey is one night's flight over one building, and holds many heat patches.

```mermaid
erDiagram
  BUILDING ||--o{ SURVEY : "has"
  SURVEY ||--|{ PATCH : "contains"
  BUILDING {
    string id
    string slug
    string name
  }
  SURVEY {
    string id
    string buildingSlug
    string date
  }
  PATCH {
    string label
    double tempC
  }
```

In MongoDB, patches live **inside** their survey, because we always read them together. That makes two collections: `buildings` and `surveys`. In PostgreSQL, each box is a table.

## Endpoints

| Request | Returns |
| --- | --- |
| `GET /api/buildings` | All buildings, by name |
| `GET /api/buildings/{slug}/surveys` | That building's surveys, newest first. 404 if the building does not exist |
| `GET /actuator/health` | Whether the service is up |

Example survey:

```json
{
  "id": "675000000000000000000001",
  "buildingSlug": "library",
  "date": "2026-12-01",
  "patches": [{ "label": "Roof", "tempC": 5.5 }]
}
```

## How it fits together

```mermaid
flowchart LR
  Web[Next.js site] -->|HTTPS| API[Spring Boot on Azure]
  API --> DB[(MongoDB Atlas)]
  GitHub -->|merge to main| API
```

## Decisions

- **Read only.** Nobody can change data through the API, so we do not need logins yet. A script adds data.
- **Donations are not stored.** The website links to an official payment page.
- **Images come later.** Store them in Azure Blob Storage and keep only their links in the database.

## MongoDB or PostgreSQL?

Both work. PostgreSQL suits this data slightly better: the shape is fixed, the relationships are clear, and comparing temperatures over years is easy in SQL. MongoDB is quicker to change and needs less setup.
