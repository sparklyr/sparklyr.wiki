## Installing Sparklyr dependencies locally

```
cd ~/sparklyr
R
> install.packages("devtools") # if you haven't done so already
> devtools::install_deps(".")  # you will need those dependencies to debug & test sparklyr
```

## Downloading correct versions of scalac

I would run through those steps on Linux. Depending on your operating system, some of those steps may vary slightly.

```
Rscript -e 'sparklyr::download_scalac(dest_path = "/tmp")'
sudo mkdir -p /opt/scala
sudo mv /tmp/scala-*/ /opt/scala
sudo chown -R root:root /opt/scala
```

## Compiling JARs

Either, run:

```
RScript configure.R
```

or add a `configure` file in the root of the project with the following contents and build as usual:

```
#!/usr/bin/env bash
R -f configure.R
```

## Updating embedded sources

Some R source files such as `sparklyr/R/core_*.R` will need to be copied into `sparklyr/inst/java/sparklyr-*.jar` files (hence the name "embedded sources"). If any of those files are modified in a commit and their copies inside `sparklyr-*.jar` files are not updated, then the current git CI workflow will fail with an error saying embedded sources are out of sync.

Syncing the embedded sources is quick and easy, just run the following:

```
cd <your sparklyr git repo>
Rscript update_embedded_sources.R

git add inst
git commit -m 'update embedded resources'
```

You can also run

```
Rscript -e 'sparklyr:::spark_verify_embedded_sources()'
```

to check embedded sources inside the jar files are up to date.