# How to Run the Test Suite including the Selenium Tests

This page should give people that want to run the OTOBO test suite some pointers.

Here is a list of what is needed to running the test suite. No worries, most batteries are included.

* some form of OTOBO installation, including
   * the database service
   * the web server
   * the OTOBO daemon
   * ElasticSearch
* the test scripts themselves
* a browser that is remote controllable for the Selenium tests, here we use a Chrome browser
   * some test date that the browser can use
   * a possibility to see what the browser is doing
* a machine where the tests runs
* one or two consoles where we can start the scripts and inspect the progress, screen and tmux are your friends

Most of what we need can be supplied by Docker images. This means that we can run everything on a single Linux machine. That's what I do in my current setup and in this tutorial.

All of the following is a work in progress and some simplification are imagined, but not yet planned. See https://github.com/RotherOSS/otobo-docker/issues/40.

First let's check our requirements. We need Git, Docker and Docker Compose. The minimal versions are documented in https://doc.otobo.org/manual/installation/stable/en/content/installation-docker.html#requirements. Furthermore install Remina on your machine.

Now let's create an installation with the current development version of OTOBO. 

## Creating local Docker images

* `mkdir ~/devel/otobo`
* `cd ~/devel/otobo`
* `git clone https://github.com/RotherOSS/otobo`
* `cd ~/devel/otobo/otobo`
* `git checkout rel-10_0`
* `./bin/docker/build_docker_images.sh`      # this takes a while, created images are tagged as local-10.0.x
* `docker images | grep local-10.0.x`        # check what we have build
   * otobo-elasticsearch                             local-10.0.x    f455cc1ca205   40 seconds ago   984MB
   * otobo-nginx-webproxy                            local-10.0.x    351846cb5cb8   44 seconds ago   168MB
   * otobo                                           local-10.0.x    e87b3ff84c95   51 seconds ago   1.6GB 

## Setting up Docker-Compose

Some extra flexibility can be earned by creating _.env_ from a customized template.

* `cd ~/devel/otobo`
* `git clone https://github.com/RotherOSS/otobo-docker.git --branch rel-10_0 --single-branch`
* `cd ~/devel/otobo/otobo-docker`
* `cp .docker_compose_env_http_selenium  dot_env.m4`
* In dot_env.m4:
    * set value for OTOBO_ROOT_PASSWORD
    * set OTOBO_WEB_PORT=81, as port 80 is often taken
    * uncomment the lines that contain `otobo_var`
* `./scripts/devel/generate_dot_env.sh --template dot_env.m4 --repository "" --tag local-10.0.x`
* ignore the potential warning about .env not existing, it is emitted only the first time

## running the test suite

* `docker-compose down -v`    **ATTENTION: this deletes deletes the database and the previous OTOBO installation**
* `docker-compose up -d`      5 services should be starting
* `./scripts/devel/prepare_selenium_container.sh`    workaround so that Chrome has access to sample data
* `docker exec -t otobo_web_1 bash -c "date ; hostname ; rm -f Kernel/Config/Files/ZZZAAuto.pm ; bin/docker/quick_setup.pl --db-password XXXX --http-port DD" `         replace password and port
* `docker stop otobo_daemon_1 ; docker exec -t otobo_web_1 bash -c " date ; hostname ; bin/docker/run_test_suite.sh" ; date ; docker start otobo_daemon_1`

## tracking progress

* `cd ~/devel/otobo_testing/otobo`
* `docker exec -t otobo_web_1 bash -c " date ; ls -l prove_*.out ; wc -l prove_*.out ; grep '^not ok ' prove_*.out | grep -v -c '# TODO'"`
* Remina: the host is `localhost` and the password is `secret`.
* copy the report file




