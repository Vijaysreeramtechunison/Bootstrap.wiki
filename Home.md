

## **1. Deployment Procedure on Linux server**
  Create root path: **`/mnt/disks/locidisk/projects/snpvariantcalling/version2`**


## **2. Install node  & NPM**
   [Refer Node](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-18-04 )

    curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash - 
    sudo apt-get install -y nodejs 
   check node version and NPM verion

    node -v 
    npm -v
   expected output 

    14.15.3 

## **3. Install Mongo DB**
 [Refer Mongo DB](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-18-04-source)

    curl -fsSL https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add - 

    apt-key list 

    echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list 

    sudo apt update 

    sudo apt install mongodb-org 

    sudo systemctl enable mongod.service 

    sudo systemctl start mongod.service 

    sudo systemctl status mongod

    sudo systemctl restart mongod

## **4. Install PM2**
[Refer PM2](https://pm2.keymetrics.io/docs/usage/process-management/)

    sudo npm install -g pm2

## **5. Install Nginx**
[Refer Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04)

    sudo apt update

    sudo apt install nginx
    sudo systemctl status nginx

    sudo systemctl stop nginx 

    sudo systemctl start nginx 
    sudo systemctl status nginx

    sudo systemctl restart nginx

   * Check Nginx config

    cat /etc/nginx/sites-available/default

## **6. Install docker**

    sudo apt install docker.io

   * Start and Automate Docker

    sudo systemctl start docker

    sudo systemctl enable docker

   * Check Version

    docker --version

## **7. Install Docker-Compose**

    sudo apt-get update

    sudo curl -L https://github.com/docker/compose/releases/download/1.29.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose

    sudo chmod +x /usr/local/bin/docker-compose

	sudo usermod -aG docker ubuntu

	sudo chown ubuntu:ubuntu /var/run/docker.sock

   * Check Version

    docker-compose --version

## **8. Aws Dev Setup**

  * Open inbound port 

        15672 
        6100
        3000
        3100

        rabitmq 	: http://3.19.86.227:15672/  
        userid/pwd      : guest 
        DB name 	: snpvariantcalling
        API 		: http://localhost:7070
        Nginx APi 	: http://3.19.86.227:6100/
        Nginx APP 	: http://3.19.86.227:3000/
        OR
        Nginx APP 	: http://3.19.86.227:3000/snp/


## **9. Build config**
**`Make all config changes and take build and copy app to Server using Filezilla`**

 Config files needs to change for deployment and check the path in each file

Example:
**`resultspath:"/mnt/disks/locidisk/projects/snpvariantcalling/version2/files/output"`**

## 9.1.Angular build

   1. Open environment.prod.ts 

      Point to API IP and Port

    ng build --prod --base-href / --output-hashing=all

   2.  Copy files from dist/fuse

## 9.2.API build

   1. open **`api/app/config/API.config`** and change the path to root path for following fields

	  * uploadpath
	  * resultspath
	  * S3bucketpath
	  * Deployment_Environment
	  * PORT
	
   2. open **`api/app/config/db.config`** and change the database name

	   module.exports = {
	     url: "mongodb://localhost:27017/snpvariantcalling"
	   };

## 9.3.Scheduler build

   1. open **`scheduler/config/API.config.js`** and change the path to root path for following fields
   
	   * resultspath
	   * shell_scriptPath
	   * baseAPIurl
	   * Deployment_Environment

   2. open **`scheduler/config/db.config`** and change the database name

	   module.exports = {
	     url: "mongodb://localhost:27017/snpvariantcalling"
	   };
## 9.4.Worker build

   1. open **`worker/config/API.config.js`** and change the path to root path for following fields

	   * resultspath
	   * shell_scriptPath
	   * baseAPIurl
	   * Deployment_Environment

## Very important

   - forkerchild.js **`worker/forkerchild.js`**

       Check forkedchild.js on worker folder

       the mini conda path needs to be same in this script "__conda_setup"

## Example path:

    ubuntu@ip-172-31-35-113:~$ pwd
        /home/ubuntu
    
   while installing conda, folder created as "miniconda3" on /home/ubuntu
   so the below path should be as.

    /home/ubuntu/miniconda3/bin/conda

    ubuntu@ip-172-31-35-113:~$ ls
        anaconda3  miniconda3    

## Example code:

    child.stdin.write(`
            __conda_setup="$('/home/ubuntu/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
            if [ $? -eq 0 ]; then
                eval "$__conda_setup"
            else
                if [ -f "/home/ubuntu/miniconda3/etc/profile.d/conda.sh" ]; then
                    . "/home/ubuntu/miniconda3/etc/profile.d/conda.sh"
                else
                    export PATH="/home/ubuntu/miniconda3/bin:$PATH"
                fi
            fi
            unset __conda_setup
    `+ "\n")

## **10. File import by Filezilla**

1. Import all the files to the path: `mnt/disks/locidisk/projects/snpvariantcalling/versison2/`


2. Add folder in root path 
    ```
    mkdir files
    cd files
    mkdir output
    mkdir uploadfile
    mkdir s3bucket
    ```
  
## **11. Install Conda**
   
    wget https://repo.anaconda.com/miniconda/Miniconda3-py37_4.8.3-Linux-x86_64.sh
   
  Check if the folder is created as "miniconda3" in /home/ubuntu/..

## **12. Copy Nginx config file from root path to Nginx server location **
   
    cd /etc/nginx/sites-available

    sudo systemctl stop nginx

    cp default default.bak

    sudo cp /mnt/disks/locidisk/projects/snpvariantcalling/versison2/nginx/default /etc/nginx/sites-available/default

    sudo nginx -t

    sudo systemctl restart nginx

## **13. Add symbolic link for script folder**
  
    ln -s /mnt/disks/locidisk/projects/snpvariantcalling/version2/script ~/variantscript

    ls ~/variantscript

## **14. Copy rabbitmq.conf from root path**
   
    cd ~/.docker-conf
    mkdir -p rabbitmq/data
    mkdir -p rabbitmq/log
    sudo cp /mnt/disks/locidisk/projects/snpvariantcalling/version2/rabitmq/rabbitmq.conf ~/.docker-conf/rabbitmq/
    
## **15. Run rabitmq Docker file**
    
    cd /mnt/disks/locidisk/projects/snpvariantcalling/version2/rabitmq
    docker-compose up -d

## **16. Install and Start all services**
## 16.1 Start Api
    
    cd ../api
    npm install
    pm2 start server.js --node-args="--max_old_space_size=5120" --name "variantapi"

## 16.2 Start scheduler
    
    cd ../scheduler
    npm install
    pm2 start bree.js --node-args="--max_old_space_size=5120" --name "scheduler"
    
## 16.3 Start worker
    
    cd ../worker
    npm install
## 16.4 For GPU or cpu multivariant
   
    pm2 start worker_Multi.js  --name "multivariant1" -- "1" "0"
    pm2 start worker_Multi.js  --name "multivariant2" -- "1" "1"
    pm2 start worker_Multi.js  --name "multivariant3" -- "1" "2"
    pm2 start worker_Multi.js  --name "multivariant4" -- "1" "3"
    
## 16.5 Start worker for Single variant
    
    pm2 start worker_Single.js  --name "singlevariant"

## **17.Import mongo db using json file**

  DB Name : **`snpvariantcalling`**

    mongoimport --db snp --collection steps --file "/mnt/disks/locidisk/projects/snpvariantcalling/version2/dbseed/steps.json" --jsonArray 

    mongoimport --db snp --collection users --file "/mnt/disks/locidisk/projects/snpvariantcalling/version2/dbseed/users.json" --jsonArray 

## **18.Necessary Tools Version (Auto install from conda)**

    trim-galore               0.6.5                         0    bioconda
    samtools                  1.7                           1    bioconda
    python                    3.7.9                h7579374_0
    bedtools                  2.29.2               hc088bd4_0    bioconda
    picard                    2.23.8                        0    bioconda
    bwa                       0.7.17               hed695b0_7    bioconda
    gatk4                     4.1.9.0                  py39_0    bioconda
    snpeff                    5.0                           0    bioconda

    Python 3.7.9
    conda 4.8.3  

## **19. Data Migration** 

 ## 19.1 Connect to prod server and export from mongo:

    mongodump -d <database_name> -o <destination_path>
    mongodump -d snpvariant -o ./(Current location)

 ## 19.2 Import to dev instance:
    
    mongorestore -d <database_name> <directory_backup>
    mongorestore -d snpvariantcalling ./snpvariantcalling(export location file) 
    
Note: check if db has value..while restore it may error in duplication.it creates new db when the db is not created


