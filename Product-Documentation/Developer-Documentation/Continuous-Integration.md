# Continuous Integration

All changes are built in a CI pipeline.
The [Pipelines][] page provides an overview over all pipelines.
The latest pipeline results for a branch are also displayed on the merge request page for the branch.

```mermaid
graph LR;

subgraph Build
    build
end

subgraph Test
    lint[lint project]
    test[test project]
end

subgraph Documentation
    doc[generate documentation]
end

subgraph Deploy
    pages
    pages-deploy[pages:deploy]
    publish
end

build-->lint;
build-->test;
lint-->doc;
test-->doc;
doc-->pages;
doc-->publish;
pages-->pages-deploy;


click build "https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/wikis/Product-Documentation/System-Documentation/Continuous-Integration#build-1" " "
click test "https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/wikis/Product-Documentation/System-Documentation/Continuous-Integration#test-project" " "
click lint "https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/wikis/Product-Documentation/System-Documentation/Continuous-Integration#lint-project" " "
click doc "https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/wikis/Product-Documentation/System-Documentation/Continuous-Integration#generate-documentation" " "
click pages "https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/wikis/Product-Documentation/System-Documentation/Continuous-Integration#pages" " "
click publish "https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/wikis/Product-Documentation/System-Documentation/Continuous-Integration#publish" " "
click pages-deploy "https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/wikis/Product-Documentation/System-Documentation/Continuous-Integration#pagesdeploy" " "
click publish "https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/wikis/Product-Documentation/System-Documentation/Continuous-Integration#publish" " "
```
    

## Stages

### Build

The build stage currently only contains one job with the same name.

#### build

This job builds the project from source:
```yaml
    - ./gradlew assemble`
```

It's artifacts (the build itself) is used in the next stage 

### Test

This stage depends on the Build-Stage and needs it's artifact. It contains two jobs:

#### Lint project

The lint job is used to do some static code analysis.
```yaml
    - ./gradlew spotlessCheck
    - ./gradlew detekt
```

Spotless is a code formatting tool that does several reformatting operations on the whole code.  
Details can be found here: https://github.com/diffplug/spotless/tree/master/plugin-gradle

Detekt is a static code analysis tool to find code smells, code complexity deficits and much more.  
Details can be found here: https://arturbosch.github.io/detekt/

#### Test project

This job runs several tests against the code:
```yaml
    - ./gradlew check -x detekt -x spotlessCheck
    - ./gradlew codeCoverageReport
```

Additionally, the code coverage is determinded and extracted in a report as an artifact.
The test job also collects the JUnit reports and uploads them to Gitlab.
This allows for trend analysis of the test results on merge requests.

### Documentation

#### generate documentation

This job runs a gradle task for [Dokka](https://github.com/Kotlin/dokka), the Kotlin homologue of JavaDoc:
```yaml
    - ./gradlew aggregatedDokka
```
Its result is a HTML-based extraction of inline documentation.

### Deploy

The jobs in this stage are only active in `master`-branch.

#### pages

This job moves the artefacts of the previous job to the needed path for automatic deployment of GitLab Pages.

```yaml
    - mv build/dokka public
```

#### pages:deploy

This job is not configured in the gitlab-ci.yml but in the [GitLab Settings](https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/pages) themself. It publishes the documentation that can then be used at http://enpro-ws2019-20.pages.informatik.uni-stuttgart.de/enpro-livingdoc

#### publish

This job publishes the built project to a local maven repository on https://gilbert.informatik.uni-stuttgart.de

```yaml
    - ./gradlew publish
```

## Merge Requests

Pipelines must succeed to merge a merge request. The calculated code coverage is displayed there too.

## Old travis-ci config

The [.travis.yml] is a remaining document from the open-source repo in github. It is not used for the EnPro.

[Pipelines]: https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/pipelines
[.travis.yml]: https://gilbert.informatik.uni-stuttgart.de/enpro-ws2019-20/enpro-livingdoc/blob/master/.travis.yml