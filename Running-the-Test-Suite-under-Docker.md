# How to Run the Test Suite including the Selenium Tests

This page should give people that want to run the OTOBO test suite some pointers. Be aware that much of the following is work in progress. See https://github.com/RotherOSS/otobo-docker/issues/40 for what might be coming.

Most of what we need can be supplied by Docker images. This means that we can run everything on a single Linux machine. That's what I do in my current setup and in this tutorial.

Here is a list of what we need to set up:

* an OTOBO installation, including
   * the database service
   * the web server
   * the OTOBO daemon
   * ElasticSearch
* the test scripts themselves
* a browser that is remote controllable for the Selenium tests, here we use a Chrome browser
   * some test data that the browser can play with
   * a possibility to see what the browser is doing
* a machine where the tests runs
* one or two consoles where we can start the scripts and inspect the progress

First let's check our requirements. We need Git, Docker and Docker Compose. The minimal versions are documented in https://doc.otobo.org/manual/installation/stable/en/content/installation-docker.html#requirements. Furthermore install Remina on your machine for watching the Chrome browser via VNC.

Now let's create an installation with the current development version of OTOBO. 

## Creating local Docker images

* `mkdir ~/devel/otobo`
* `cd ~/devel/otobo`
* `git clone https://github.com/RotherOSS/otobo`
* `cd ~/devel/otobo/otobo`
* `git checkout rel-10_0`
* `./bin/docker/build_docker_images.sh`      # this takes a while, created images are tagged as local-10.0.x
* `docker images | grep local-10.0.x`        # check what we have actually built something
   * otobo-elasticsearch                             local-10.0.x    f455cc1ca205   40 seconds ago   984MB
   * otobo-nginx-webproxy                            local-10.0.x    351846cb5cb8   44 seconds ago   168MB
   * otobo                                           local-10.0.x    e87b3ff84c95   51 seconds ago   1.6GB 

## Setting up Docker-Compose

Some extra flexibility can be earned by creating _.env_ from a customized template. The code for the Docker setup changes only slowly, so we get away with fetching a single branch. See https://doc.otobo.org/manual/installation/stable/en/content/installation-docker.html .

* `cd ~/devel/otobo`
* `git clone https://github.com/RotherOSS/otobo-docker.git --branch rel-10_0 --single-branch`
* `cd ~/devel/otobo/otobo-docker`
* `cp .docker_compose_env_http_selenium  dot_env.m4`
* In dot_env.m4:
    * set value for OTOBO_ROOT_PASSWORD
    * set OTOBO_WEB_PORT=81, as port 80 is often taken
    * uncomment the two lines that contain `otovar_REPOSITORY()`
* `./scripts/devel/generate_dot_env.sh --template dot_env.m4 --repository "" --tag local-10.0.x`
    * create the _.env_ file which holds the setup for Docker Compose
    * ignore the potential warning about .env not existing, the warning is emitted only the first time
* `docker-compose down -v`
    * just to make sure that no old services are running    
    * **ATTENTION: this deletes deletes the database and the previous OTOBO installation**
* `docker-compose up -d`
    * this pulls in some more images: Redis and Chrome
* `docker-compose ps`
    * `otobo_daemon_1            /opt/otobo_install/entrypo ...   Up                                      `
    * `otobo_db_1                docker-entrypoint.sh --max ...   Up      3306/tcp                        `
    * `otobo_elastic_1           /tini -- /usr/local/bin/do ...   Up      9200/tcp, 9300/tcp              `
    * `otobo_redis_1             docker-entrypoint.sh redis ...   Up      6379/tcp                        `
    * `otobo_selenium-chrome_1   /opt/bin/entry_point.sh          Up      4444/tcp, 0.0.0.0:5900->5900/tcp`
    * `otobo_web_1               /opt/otobo_install/entrypo ...   Up      0.0.0.0:81->5000/tcp        `  

## running the test suite

The services should be running now, but we still need to do some setup before the test scripts can run.

* `docker exec -t otobo_web_1 bash -c "rm -f Kernel/Config/Files/ZZZAAuto.pm ; bin/docker/quick_setup.pl --db-password XXXX --http-port 81"`
    * port is 81 because that value was set in _.env_
    * replace the DB password with the value from _.env_
    * quick_setup.pl is quicker than running the installer manually
    * _Finished running bin/docker/quick_setup.pl_ indicates success
* `docker stop otobo_daemon_1 ; docker exec -t otobo_web_1 bash -c "bin/docker/run_test_suite.sh" ; docker start otobo_daemon_1`
    * The daemon should not be running during the test suite
    * takes about 1.4 h on my notebook

## tracking progress

Switch to another console.

* `cd ~/devel/otobo/otobo`
* `docker exec -t otobo_web_1 bash -c " date ; ls -l prove_*.out ; wc -l prove_*.out ; grep '^not ok ' prove_*.out | grep -v -c '# TODO'"`
* Use Remina for watching Chrome. The host is `localhost` and the password is `secret`.
* `docker cp otobo_web_1:/opt/otobo/prove_10.0.x_2021-06-02-140536.out .`
    * use the file name from the command before

## Getting out of a mess

Sometimes everyting becomes messed up. Services don't shut down or start up properly. docker-proxy processes still run even if all containers are stopped. In this case try:

* sudo service docker stop
* sudo rm -f /var/lib/docker/network/files/local-kv.db
* sudo service docker start

See https://stackoverflow.com/questions/39130263/docker-proxy-using-port-when-no-containers-are-running?utm_source=pocket_mylist

## TODO:

* copy the test report in a subfolder, this simplifies the `docker cp` command


