### Code Layout

Moltimate's Backend follows a standard Spring Boot directory layout, roughly in accordance with [Apache Maven's Standard Directory Layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html). A visual directory tree is available at the bottom of this page.

This backend exposes a REST API which is called by the [moltimate-frontend](https://github.com/moltimate/moltimate-frontend). The API documentation can be viewed [here](http://moltimate.appspot.com/swagger-ui.html).

### Major Features

### Directory Tree
For compactness, many files have been omitted from this directory tree.

```
├── LICENSE (GNU General Public License v2.0)
├── README.md
├── WEB-INF (GCP App Engine configurations)
├── pom.xml
├── secrets (contains encrypted GCP credentials for automated deployments)
└── src
    ├── main
    │   ├── appengine (GCP App Engine configurations)
    │   ├── java
    │   │   └── org
    │   │       └── moltimate
    │   │           └── moltimatebackend
    │   │               ├── Application.java
    │   │               ├── config (profile-specific configurations)
    │   │               ├── constant (global constant values)
    │   │               ├── controller (REST controllers)
    │   │               ├── dto (general dtos)
    │   │               │   └── request (REST request dtos)
    │   │               │   └── response (REST response dtos)
    │   │               ├── exception (custom exceptions)
    │   │               ├── model (database models)
    │   │               ├── parser (data file parsers)
    │   │               ├── repository (JPA / Hibernate repositories)
    │   │               ├── service (business logic)
    │   │               ├── util (stateless business logic w/ no database interaction)
    │   │               └── validation (small static validate methods)
    │   └── resources (spring profiles)
    │       ├── motifdata (version-locked sources of active site data)
    │       └── static (version-locked bundled moltimate-frontend)
    └── test
        └── java
            └── org
                └── moltimate
                    └── moltimatebackend
                        └── service
                            └── AlignmentTest.java
```
