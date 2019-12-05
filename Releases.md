### Checklist

First build,
- [ ] Update versions in the `DESCRIPTION` file and `NEWS` file.
- [ ] Update default Livy Jars in `livy_config()`, see [livy_connection.R#L568](https://github.com/rstudio/sparklyr/blob/eba5d376f710251205623ca9b372aeb556edf573/R/livy_connection.R#L568)

Second test,

- [ ] Ensure Travis and AppVeyor tests are passing.
- [ ] Regenerate README to validate main use casese.
- [ ] Test EMR yarn-client connection.
- [ ] Test EMR yarn-cluster connection.
- [ ] Test HDInsights Livy connection.
- [ ] Test Databricks gateway connection.

Third, build official binary, test in CRAN and submit.
- [ ] Build package locally running `R CMD build sparklyr`
- [ ] Check packages is ready for CRAN with `R CMD check --as-cran <sparklyr-package>`
- [ ] Validate build with [win-builder.r-project.org](https://win-builder.r-project.org/). 
- [ ] Submit to CRAN with [cran.r-project.org/submit.html](https://cran.r-project.org/submit.html).

**Note:** Last step requires email confirmation from current maintainer. If maintainer needs to change at some point and the current maintainer is not available, we would need to ask by email to CRAN to update the maintainer. Ideally, if there is a maintainer change, the maintainer name should be change in a CRAN submission.