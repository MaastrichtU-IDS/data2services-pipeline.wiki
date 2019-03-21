# Windows

*Disclaimer:* the pipeline has not been test on Windows as extensively as on Linux, and Windows is not as stable so you might encounter some issues. Feel free to document them in [issues](https://github.com/MaastrichtU-IDS/data2services-pipeline/issues), especially if a you have found a solution.

All windows scripts are in the **`windows_scripts` folder** and designed to be run from this directory.

```powershell
cd windows_scripts
```

## Build

* You **need to download** [Apache Drill installation bundle](https://drill.apache.org/download/) and [GraphDB standalone zip](https://www.ontotext.com/products/graphdb/) (register to get an email with download URL).

* Build the images

```shell
build.bat

# Create graphdb and graphdb-import directories in /data
mkdir /data/graphdb
mkdir /data/graphdb-import
```

## Drill and GraphDb for Development

In a production environment it is considered that both **Apache Drill** and **GraphDB** services are present. Use `docker-compose` to start them. Other RDF stores should also work, but have not been tested yet.

Be careful, you might want to change the volumes to add the disk location required on Windows: `c:/data:/data:ro`

```shell
# Start Apache Drill and GraphDB
docker-compose up -d
# Stop
docker-compose down
```

Create "*test*" repository by accessing http://localhost:7200/repository

## Run with convenience scripts

**Edit the bat files** to set your parameters. You can also manually [run the Docker commands](https://github.com/MaastrichtU-IDS/data2services-pipeline/#run-using-docker-commands) for better control of the workflow.

```shell
# Run xml2rdf for XML files. Edit the script
run-xml.bat

# Run AutoR2RML for Tabular files and RDB. Edit the script
run-r2rml.bat
```
