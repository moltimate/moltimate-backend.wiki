Moltimate's Backend follows a standard Spring Boot directory layout, roughly in accordance with [Apache Maven's Standard Directory Layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html).

```
├── LICENSE (GNU General Public License v2.0)
├── README.md
├── WEB-INF
│   └── appengine_web.xml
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
    │   │               ├── ServletInitializer.java
    │   │               ├── config
    │   │               │   ├── DevConfiguration.java
    │   │               │   └── ProdConfiguration.java
    │   │               ├── constant
    │   │               │   └── AminoAcidType.java
    │   │               ├── controller (REST controllers)
    │   │               ├── dto (general dtos)
    │   │               │   └── request (REST request dtos)
    │   │               ├── exception (custom exceptions)
    │   │               ├── model (database models)
    │   │               ├── parser (data file parsers)
    │   │               ├── repository (JPA / Hibernate repositories)
    │   │               ├── service (business logic)
    │   │               ├── util (stateless business logic w/ no database interaction)
    │   │               └── validation (small static validate methods)
    │   └── resources (spring profiles)
    │       ├── application-dev.yml
    │       ├── application-prod.yml
    │       ├── application.yml
    │       ├── banner.txt
    │       ├── motifdata (version-locked sources of active site data)
    │       │   ├── csa_curated_data.csv
    │       │   └── promol_active_sites.csv
    │       └── static (version-locked bundled moltimate-frontend)
    │           ├── favicon.png
    │           ├── index.html
    │           ├── main.css
    │           └── main.js
    └── test
        └── java
            └── org
                └── moltimate
                    └── moltimatebackend
                        └── service
                            └── AlignmentTest.java
```