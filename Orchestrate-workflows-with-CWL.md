The [Common Workflow Language](https://www.commonwl.org/) can be used to define workflows of Docker containers from the Data2Services ecosystem.

At the moment we will use the [cwltool](https://github.com/common-workflow-language/cwltool) reference implementation on Ubuntu. Feel free to use your favorite implementation of CWL.

```shell
sudo apt install cwltool
```

## [cwl-runner](https://www.commonwl.org/user_guide/) documentation

* [Run in Docker](https://www.commonwl.org/user_guide/07-containers/)
* [Docker additional param for Java](https://www.commonwl.org/user_guide/08-arguments/index.html)
* [Environment variable](https://www.commonwl.org/user_guide/12-env/index.html)
* [Writing workflows](https://www.commonwl.org/user_guide/21-1st-workflow/index.html)
* [Nested workflows](https://www.commonwl.org/user_guide/22-nested-workflows/index.html)
* [Metadata and ontology in CWL](https://www.commonwl.org/user_guide/17-metadata/)

## [Dockstore](https://dockstore.org/)

Developed by the [Cancer Genome Collaboratory](https://www.cancercollaboratory.org/), it is an open platform used by the [GA4GH](https://genomicsandhealth.org/) for sharing Docker-based tools described with the [Common Workflow Language (CWL)](http://www.commonwl.org/), the [Workflow Description Language (WDL)](https://software.broadinstitute.org/wdl/), or [Nextflow (NFL)](https://www.nextflow.io/)

* [Dockstore CWL documentation](https://docs.dockstore.org/docs/prereqs/getting-started-with-cwl/)
* [Example of Dockstore Workflow](https://dockstore.org/workflows/github.com/acoffman/dockstore-test:master?tab=info) with 2 docker container chained with output/input
* [Install Dockstore CLI](https://dockstore.org/quick-start)
* [Extended metadata for Dockstore](https://docs.dockstore.org/docs/publisher-tutorials/best-practices/#extended-metadata)

## [Rabix Composer](https://rabix.io/)

Graphical UI to build CWL Workflows. See on [GitHub](https://github.com/rabix/composer)