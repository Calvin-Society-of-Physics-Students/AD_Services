# Build the back end

Do the steps in order. Each ends with a **Check**. This guide uses MongoDB. The PostgreSQL version is in [03-postgresql.md](03-postgresql.md).

## 1. Check Java

Run `java -version`. You have Java 23, which works. The project targets Java 21 because Azure supports it.

## 2. Create the project

Run this from the `AD_Services` folder:

```bash
git switch -c feature/api
curl -fsS https://start.spring.io/starter.zip -d type=maven-project -d language=java -d javaVersion=21 -d groupId=edu.calvin.drone -d artifactId=services -d name=services -d packageName=edu.calvin.drone -d dependencies=web,data-mongodb,actuator -o starter.zip
unzip starter.zip && rm starter.zip
```

**Check:** `./mvnw -version` prints a Maven version. You do not need to install Maven.

## 3. Create the free database

1. Sign up at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) and create a **Free** cluster. Choose Azure as the provider if it is offered.
2. Create a database user. Use a long password with only letters and numbers.
3. Under network access, allow `0.0.0.0/0`. Any computer can then try to connect, so the password is your protection.
4. Select **Connect → Drivers** and copy the connection string. Put your password in it, and add `drone` before the `?`:

```text
mongodb+srv://USER:PASSWORD@YOUR-CLUSTER.mongodb.net/drone?retryWrites=true
```

This string is a secret. Never commit it. Set it in your terminal:

```bash
export MONGODB_URI='paste it here'
```

**File: `functions/seed.js`**

```js
// Replaces all buildings and surveys with made-up sample data.
db.buildings.deleteMany({});
db.surveys.deleteMany({});

db.buildings.createIndex({ slug: 1 }, { unique: true });
db.surveys.createIndex({ buildingSlug: 1, date: -1 });

db.buildings.insertMany([
  { slug: "library", name: "Library (sample)" },
  { slug: "science", name: "Science Building (sample)" },
]);

db.surveys.insertMany([
  { buildingSlug: "library", date: "2026-11-01", patches: [{ label: "Roof", tempC: 8.5 }, { label: "North wall", tempC: 3 }] },
  { buildingSlug: "library", date: "2026-12-01", patches: [{ label: "Roof", tempC: 5.5 }, { label: "North wall", tempC: -1 }] },
  { buildingSlug: "science", date: "2026-12-01", patches: [{ label: "Roof", tempC: 11 }, { label: "Door", tempC: 16 }] },
]);

print(`Added ${db.buildings.countDocuments()} buildings and ${db.surveys.countDocuments()} surveys`);
```

```bash
mongosh "$MONGODB_URI" functions/seed.js
```

**Check:** it prints `Added 2 buildings and 3 surveys`.

## 4. Write the API

**File: `src/main/resources/application.properties`** (replace everything)

```properties
spring.application.name=services
server.port=${PORT:8080}
spring.mongodb.uri=${MONGODB_URI:mongodb://localhost:27017/drone}
app.cors-origins=${CORS_ORIGINS:http://localhost:3000}
```

**File: `src/main/java/edu/calvin/drone/Building.java`**

```java
package edu.calvin.drone;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

@Document("buildings")
public record Building(@Id String id, String slug, String name) {}
```

**File: `src/main/java/edu/calvin/drone/Survey.java`**

```java
package edu.calvin.drone;

import java.util.List;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

@Document("surveys")
public record Survey(@Id String id, String buildingSlug, String date, List<Patch> patches) {
    public record Patch(String label, double tempC) {}
}
```

**File: `src/main/java/edu/calvin/drone/BuildingRepository.java`**

```java
package edu.calvin.drone;

import java.util.List;
import org.springframework.data.mongodb.repository.MongoRepository;

// Spring writes these queries for you, based on the method names.
public interface BuildingRepository extends MongoRepository<Building, String> {
    List<Building> findAllByOrderByNameAsc();
    boolean existsBySlug(String slug);
}
```

**File: `src/main/java/edu/calvin/drone/SurveyRepository.java`**

```java
package edu.calvin.drone;

import java.util.List;
import org.springframework.data.mongodb.repository.MongoRepository;

public interface SurveyRepository extends MongoRepository<Survey, String> {
    List<Survey> findByBuildingSlugOrderByDateDesc(String buildingSlug);
}
```

**File: `src/main/java/edu/calvin/drone/BuildingController.java`**

```java
package edu.calvin.drone;

import java.util.List;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/api/buildings")
public class BuildingController {
    private final BuildingRepository buildings;
    private final SurveyRepository surveys;

    public BuildingController(BuildingRepository buildings, SurveyRepository surveys) {
        this.buildings = buildings;
        this.surveys = surveys;
    }

    @GetMapping
    public List<Building> all() {
        return buildings.findAllByOrderByNameAsc();
    }

    @GetMapping("/{slug}/surveys")
    public List<Survey> surveys(@PathVariable String slug) {
        if (!buildings.existsBySlug(slug)) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Building not found");
        }
        return surveys.findByBuildingSlugOrderByDateDesc(slug);
    }
}
```

**File: `src/main/java/edu/calvin/drone/CorsConfig.java`**

```java
package edu.calvin.drone;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

// Browsers block a site from calling our API unless we list that site here.
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    private final String[] origins;

    public CorsConfig(@Value("${app.cors-origins}") String[] origins) {
        this.origins = origins;
    }

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**").allowedOrigins(origins).allowedMethods("GET");
    }
}
```

Start it in the terminal where you set `MONGODB_URI`:

```bash
./mvnw spring-boot:run
```

**Check:** http://localhost:8080/api/buildings shows two buildings. With the front end also running, http://localhost:3000/data works.

## 5. Write the tests

These use fake repositories, so they do not need a database.

**File: `src/test/java/edu/calvin/drone/BuildingControllerTest.java`**

```java
package edu.calvin.drone;

import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

@WebMvcTest(BuildingController.class)
class BuildingControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean BuildingRepository buildings;
    @MockitoBean SurveyRepository surveys;

    @Test
    void listsBuildingsForTheWebsite() throws Exception {
        when(buildings.findAllByOrderByNameAsc()).thenReturn(List.of(new Building("1", "library", "Library")));

        mvc.perform(get("/api/buildings").header("Origin", "http://localhost:3000"))
            .andExpect(status().isOk())
            .andExpect(header().string("Access-Control-Allow-Origin", "http://localhost:3000"))
            .andExpect(jsonPath("$[0].slug").value("library"));
    }

    @Test
    void returnsSurveysWithPatches() throws Exception {
        when(buildings.existsBySlug("library")).thenReturn(true);
        when(surveys.findByBuildingSlugOrderByDateDesc("library")).thenReturn(List.of(
            new Survey("s1", "library", "2026-12-01", List.of(new Survey.Patch("Roof", 5.5)))));

        mvc.perform(get("/api/buildings/library/surveys"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$[0].patches[0].tempC").value(5.5));
    }

    @Test
    void returns404ForAnUnknownBuilding() throws Exception {
        mvc.perform(get("/api/buildings/nope/surveys")).andExpect(status().isNotFound());
    }
}
```

```bash
./mvnw verify
```

**Check:** it ends with `BUILD SUCCESS`.

Next: [put it online](02-deploy.md).
