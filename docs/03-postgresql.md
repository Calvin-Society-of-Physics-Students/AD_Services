# The PostgreSQL version

Use this to compare the two, or to build with PostgreSQL instead. The API and the website stay the same.

## Side by side

| Job | MongoDB | PostgreSQL |
| --- | --- | --- |
| Shape of the data | `@Document` records | Tables, plus `@Entity` classes |
| Patches | Inside the survey | Their own table, linked by an ID |
| Changing the shape | Change the Java code | Write a migration and have it reviewed |
| Dependencies | `data-mongodb` | `data-jpa,flyway,postgresql` |
| Repository | `MongoRepository` | `JpaRepository` |
| Connection | `spring.mongodb.uri` | `spring.datasource.url` |
| Free hosting | MongoDB Atlas | Azure Database for PostgreSQL, free for 12 months for new customers |

## What a migration is

A migration is a numbered SQL file that changes the database. Flyway runs each new file once, in order, when the app starts. Never edit one that has already run. Add another file instead.

**Migration: `src/main/resources/db/migration/V1__create_tables.sql`**

```sql
CREATE TABLE buildings (
  id   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  slug TEXT NOT NULL UNIQUE,
  name TEXT NOT NULL
);

CREATE TABLE surveys (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  building_id BIGINT NOT NULL REFERENCES buildings (id),
  date        DATE NOT NULL,
  UNIQUE (building_id, date)
);

CREATE TABLE patches (
  id        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  survey_id BIGINT NOT NULL REFERENCES surveys (id) ON DELETE CASCADE,
  label     TEXT NOT NULL,
  temp_c    DOUBLE PRECISION NOT NULL
);

CREATE INDEX patches_survey_id ON patches (survey_id);
```

**Migration: `src/main/resources/db/migration/V2__add_building_year.sql`**

```sql
-- Optional column, so the version of the app that is already running keeps working.
ALTER TABLE buildings ADD COLUMN year_built INTEGER;
```

## The same question in both

"How has the library roof changed over time?"

```js
db.surveys.aggregate([
  { $match: { buildingSlug: "library" } },
  { $unwind: "$patches" },
  { $match: { "patches.label": "Roof" } },
  { $sort: { date: 1 } },
  { $project: { _id: 0, date: 1, tempC: "$patches.tempC" } },
]);
```

```sql
SELECT s.date, p.temp_c
FROM patches p
JOIN surveys s ON s.id = p.survey_id
JOIN buildings b ON b.id = s.building_id
WHERE b.slug = 'library' AND p.label = 'Roof'
ORDER BY s.date;
```

## Try it in 10 minutes

You already have `psql`. If the first command cannot connect, start PostgreSQL with `brew services start postgresql@17`.

```bash
createdb drone_practice
psql drone_practice -f src/main/resources/db/migration/V1__create_tables.sql
psql drone_practice -f src/main/resources/db/migration/V2__add_building_year.sql
psql drone_practice -c '\d buildings'
dropdb drone_practice
```

Create the two migration files first. Do not merge them into the MongoDB version: they do nothing without Flyway.

## What to look for when reviewing a migration

- Will the version that is running now still work after it?
- Does it delete anything?
- Will it lock a large table?
- How would we undo it?
