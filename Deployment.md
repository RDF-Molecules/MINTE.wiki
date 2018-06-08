# Deployment Silk - MINTE

Here will explain how deploy our project on DigitalOcean installing the necessary resources and your respective configutations. 

 - [Create DigitalOcean droplet](#coc)
 - [Create and configure SWAP](#question)
 - [Deploy Silk](#feature)
 - [Deploy MINTE](#submit)

## <a name="coc"></a> Create DigitalOcean droplet
this is a scalable compute service in the cloud and easy to use and configure. Please if you need more about DigitalOcean read [Docs](https://www.digitalocean.com/community/tags/product-documentation/tutorials).

- To create a droplet on DigitalOcean firstable should have an account, after that you most be follow this [steps](https://www.digitalocean.com/community/tags/product-documentation/tutorials).
To it works for our projects, when you are creating the droplet should choose docker in One-click-apps tab.
- Install Java 8 following this [steps](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04).

- Install sbt following this [steps](https://www.scala-sbt.org/1.0/docs/Installing-sbt-on-Linux.html).

## <a name="question"></a> Create and configure SWAP

Some cases we need add virtual memory to support two or more projects running in the same server when we want test our application in produccion like a staging and don't need a big server, so we can deploy doing this gadget.

For do that follow the next steps:
- Create a swapfile typing:

`$ sudo fallocate -l 1G /swapfile`

    You can modify the size of swap, in this case is used 1G

- Verify correct amount of space typing:

    `$ ls -lh /swapfile`

- This file most be available only for root user, so we change permissions typing;

    `$ sudo chmod 600 /swapfile`

- Verify if permissions was changed:

    `$ ls -lh /swapfile`

- We can now mark the file as swap space by typing:

    `$ sudo mkswap /swapfile`

- Now should enable the swap file to the operating system can use it typing:

    `$ sudo swapon /swapfile`

- For now our changes are valid in the current session, to make permanent this changes we need execute this command:

    `$ sudo cp /etc/fstab /etc/fstab.bak`

## <a name="feature"></a> Deploy Silk

Follow the next steps:
- Create folder for Silk project typing:

    `$ sudo mkdir -p ../../var/silk`

- Clone repository within these folder typing:

    `$ git clone https://github.com/RDF-Molecules/rdf-molecules-mappings.git`

- Run Silk workbeach

    `$ sbt -Dworkspace.provider.file.dir=<data-integration-workspace path>/Workspace -Dhttp.port=9005 -Dparser.text.maxLength=1024K "project workbench" run`

- Package Silk 

    `$ sbt "project workbench" universal:package-zip-tarball`

- Create Docker image

    `$ docker build -t lidakra/silk:latest .`

- Run Docker the container

    `$ docker run -i -t -p 9005:9005 --name silk-data-integration lidakra/silk:latest /bin/bash`

## <a name="submit"></a> Deploy MINTE

Follow the next steps:
- Create folder for MINTE project typing:

    `$ sudo mkdir -p ../../var/minte`

- Clone repository within these folder typing:

    `$ git clone https://github.com/RDF-Molecules/MINTE`

- Compile project

    `$ sbt compile`

- Package Silk 

    `$ sbt package universal:packageZipTarball`

- Create Docker image

    `$ docker build -t lidakra/fuhsen:v1.5.4 .`

- Run Docker the container

    `$ docker run --net=fuhsen-net -d -p 9000:9000 --name fuhsen lidakra/fuhsen:v1.5.4`
