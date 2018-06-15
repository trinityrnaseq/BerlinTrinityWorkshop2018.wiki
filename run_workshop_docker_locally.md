# Running the workshop docker locally

Note, these instructions are for Mac and Linux users.  Windows users will need to adjust accordingly.

## Download and install Docker:

You can get the docker software free here:

    https://www.docker.com/community-edition

## Downloading/Installing the Workshop Docker image:

Open up a terminal and run the following command:

    %  docker pull trinityctat/berlin2018 



## Setting up a workspace on your computer:

Create a directory in your home area:

    %  cd $HOME

    %  mkdir trinity_workshop

    %  cd trinity_workshop

Download the sample data provided for the workshop:

    %  wget https://data.broadinstitute.org/Trinity/RNASEQ_WORKSHOP/TRINITY_Berlin_2017_ws_data_bundle.tar.gz

>Note, if you don't have wget installed, you can just download it directly from your web browser.  If it puts it in your $HOME/Downloads/ folder, just move it here after it finishes downloading.

Unpack it:

    %  tar xvf TRINITY_Berlin_2017_ws_data_bundle.tar.gz


## Running the workshop docker:

Run the following command to launch a docker container:

    %  docker run --rm -v `pwd`:/home/training \
          -v `pwd`/workshop_shared/shared:/home/training/shared_ro:ro \
          -v `pwd`:/var/www/html \
          -v `pwd`/workshop_shared/js:/var/www/html/js:ro \
          -v `pwd`/workshop_shared/css:/var/www/html/css:ro \
          -p 10000:22 -p 8000:80 -p 9000:443  --name trinity_user \
          trinityctat/berlin2018


(Still under construction)

