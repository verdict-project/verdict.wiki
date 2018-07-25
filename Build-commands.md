## Run Tests

```bash
mvn clean test
```


## Package

```bash
mvn -DskipTests -DpackagePhase=true clean package
```


## Deploy

```bash
mvn -DskipTests -DdeployPhase=true clean deploy

```

# How variables affect profiles

The variable names are in the header row. The profile IDs are in the first column.

| Profile ID               | testPhase (default) | packagePhase | deployPhase |
|--------------------------|---------------------|--------------|-------------|
| spark-compile            | on                  | off          | off         |
| spark-provided           | off                 | on           | on          |
| assemble-dependencies    | off                 | on           | off         |
| assemble-no-dependencies | off                 | off          | on          |
| sonatype-release         | off                 | off          | on          |