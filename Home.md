# Introduction
This section will show step-by-step guide on how expose two command-line programs as single REST service. This service will provide information about memory on target machine and converts HTML into PDF.

Initial setup:
* Linux-based OS. Note that **go2rest** may run on every platform supported by Go compiler so OS limitation introduced just for this example.
* Build **go2rest** using `go build`
* Install [pandoc](https://pandoc.org/) command-line program
* Ensure that you have `free` command-line program as a part of your distribution

## Write RAML file
The first step is to describe shape of your REST API using [RAML 1.0](https://github.com/raml-org/raml-spec/blob/master/versions/raml-10/raml-10.md) markup language with some extensions required by **go2rest**.

You can use the following template as starting point for API description:
```yaml
#%RAML 1.0
title: Service Name
version: v1
baseUri: http://url.to.your.api
annotationTypes:
  exitCode: integer
  command-pattern: string
```
**go2rest** extends RAML-based description of API using annotations described in `annotationTypes` section. This is mandatory section for every description of API consumes by **go2rest**. Annotations is a standard way to provide extensions to RAML markup according with RAML Specificiation. Therefore, RAML documentation generator correctly understands these annotations. Let's take a look at these annotations:
* **command-pattern** describes text template used to define command-line program to execute and its arguments. Some of arguments can be replaced with placeholder which actual value will be extracted from HTTP request and placed into command
* **exitCode** required for mapping between process exit code and HTTP status code. This help to obtain correct status code in HTTP response according with exit code of process. All data in `stderr` will be included into HTTP response. 

Let's create first API endpoint that allows to obtain memory status of hosting machine in text format:
```yaml
#%RAML 1.0
title: New Microservice
version: v1
baseUri: http://localhost
annotationTypes:
  exitCode: integer
  command-pattern: string
/memory:
  get:
    queryParameters:
      uom:
        type: string
        required: false
        default: m
        description: | 
          Unit of measurement. Possible values: m (megabytes), k (kilobytes), g (gigabytes)
    (command-pattern): free -{{.uom}}
    responses:
      200:
        description: OK
        (exitCode): 0
        body:
          text/plain:
            type: string
/convert/html2pdf:
  post:
    (command-pattern): pandoc {{.body}} -t latex
    body:
      text/html:
        description: HTML content to be converted into PDF file
        type: file
    responses:
      200:
        description: OK
        (exitCode): 0
        body:
          application/pdf:
            type: file
```
# Supported RAML features