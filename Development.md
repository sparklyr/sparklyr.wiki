# Compiling JARs

Either, run:

```
RScript configure.R
```

or add a `configure` file in the root of the project with the following contents and build as usual:

```
#!/usr/bin/env bash
R -f configure.R
```