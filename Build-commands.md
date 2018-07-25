## Package

```bash
mvn -DskipTests -Dwith-dependencies=true package
```


## Run Tests


## Run Tests with Private-resources


## Deploy

```bash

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