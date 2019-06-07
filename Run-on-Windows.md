*Disclaimer:* the pipeline has not been tested on Windows as extensively as on Linux, and Windows is not as stable so you might encounter some issues. Feel free to document them in [issues](https://github.com/MaastrichtU-IDS/data2services-pipeline/issues), especially if a you have found a solution.

All windows scripts are in the `resources/windows_scripts` folder and designed to be run from this directory.

```powershell
cd resources/windows_scripts
```

### Install and fix Docker

* Install [here](https://docs.docker.com/docker-for-windows/install/). You will need to create an account on Docker Hub for Windows.

* Virtualization and Hyper-V must be **activated**.
  * Docker will propose to install virtualization automatically after the Docker installation if they are not installed.
  * Note that Docker Hyper-V is not available for Windows 10 Home edition (you will need Pro or Enterprise edition)
  * If you still have issues with activating virtualization, check [here](https://docs.docker.com/docker-for-windows/troubleshoot/#virtualization).

* Share drive in Docker > `Settings` > `Shared Drives` > Share Drive C (or the on available, **you will need to work in this drive**, Docker will only be able to access data in Shared Drives)

* Firewall detected issue: common, see with your it or desactivate your firewall

* If Docker can't access internet when building you might want to change the DNS (to use Google's one). E.g.: `wget: unable to resolve host address`: `Docker Settings > Network > DNS Server > Fixed: 8.8.8.8`


## Clone

Open the `Git Bash` application to download the directory with git. And execute the following commands to download the code required to run the pipeline:

```shell
# IMPORTANT: fix a bug on Windows. Newline causing Apache Drill execution to fail:
# Standard_init_linux.go:175 exec user process caused no such file
git config --global core.autocrlf false

git clone --recursive https://github.com/MaastrichtU-IDS/data2services-pipeline.git
```

## Build

* You **need to download** [Apache Drill installation bundle](https://drill.apache.org/download/) and [GraphDB standalone zip](https://www.ontotext.com/products/graphdb/)
  * Register to get an email with download URL: request the `Free version`
  * `Download as standalone server`: a zip file
* Put Apache Drill and GraphDB files in their own folder in the `data2services-pipeline` git repository (let thenm unzipped)

* Build the images

```shell
cd resources/windows_scripts
./build.bat

# Create graphdb and graphdb-import directories in /data
mkdir /data/graphdb
mkdir /data/graphdb-import
```

## Drill and GraphDb for Development

In a production environment it is considered that both **Apache Drill** and **GraphDB** services are present. Use `docker-compose` to start them. Other RDF stores should also work, but have not been tested yet.

Be careful, you might want to change the volumes to add the disk location required on Windows: `c:/data:/data:ro`

```shell
# Start Apache Drill
docker run -dit --rm -p 8047:8047 -p 31010:31010 --name drill -v c:/data:/data:ro apache-drill
# Start GraphDB
docker run -d --rm --name graphdb -p 7200:7200 -v c:/data/graphdb:/opt/graphdb/home -v c:/data/graphdb-import:/root/graphdb-import graphdb
```

Try with `docker-compose`:
```shell
# Start Apache Drill and GraphDB. Make sure you fixed the shared volumes with c: or d:
docker-compose up -d
# Stop
docker-compose down
```

Create "*test*" repository by accessing http://localhost:7200/repository

## Known issues

### Shared drives
You might need to allow drives to be share volumes (C: and D: for instance)

Go to Docker menu > `Settings...` > `Shared Drives` > Check the drives you want to share (C: and D:) > `Apply`

## Run with convenience scripts

**Edit the bat files** to set your parameters. You can also manually [run the Docker commands](https://github.com/MaastrichtU-IDS/data2services-pipeline/#run-using-docker-commands) for better control of the workflow.

```shell
# Run xml2rdf for XML files. Edit the script
run-xml.bat

# Run AutoR2RML for Tabular files and RDB. Edit the script
run-r2rml.bat
```
