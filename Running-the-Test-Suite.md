# Some Notes on How to Run the Test Suite

This is the setup I currently use. That does not mean that it is the best or the most simple way. All services, including the service running Chrome, run under Docker. The host is a Linux machine. My user is in  the *docker* group.

See also https://github.com/RotherOSS/otobo-docker/issues/40.

## Creating the local Docker images

* `mkdir ~/devel/otobo_testing`
* _cd ~/devel/otobo_testing_
* `git clone https://github.com/RotherOSS/otobo`
* `cd ~/devel/otobo_testing/otobo`
* `git checkout rel-10_0`
* `./bin/docker/build_docker_images.sh`
* `docker images | grep local-10.0.x`
   * otobo-elasticsearch                             local-10.0.x    f455cc1ca205   40 seconds ago   984MB
   * otobo-nginx-webproxy                            local-10.0.x    351846cb5cb8   44 seconds ago   168MB
   * otobo                                           local-10.0.x    e87b3ff84c95   51 seconds ago   1.6GB 


## Setting up Docker-Compose
* `cd ~/devel/otobo_testing`
* `git clone https://github.com/RotherOSS/otobo-docker.git --branch rel-10_0 --single-branch`
* `cd ~/devel/otobo_testing/otobo`
* Create a self-signed cert as loosely described in https://doc.otobo.org/manual/installation/stable/en/content/installation-docker.html
* Create a Docker volume for nginx as described above
* In dot_env.m4:
    * set value for OTOBO_ROOT_PASSWORD
    * set value for OTOBO_WEB_PORT, as port 80 is often taken
    * set OTOBO_NGINX_SSL_CERTIFICATE=/etc/nginx/ssl/otobo_nginx-selfsigned.crt
    * set OTOBO_NGINX_SSL_CERTIFICATE_KEY=/etc/nginx/ssl/otobo_nginx-selfsigned.key
    * uncomment the lines that contain `otobo_var`
* `./scripts/devel/generate_dot_env.sh --template dot_env.m4 --repository "" --tag local-10.0.x`
* ignore: cp: Aufruf von stat für '.env' nicht möglich: Datei oder Verzeichnis nicht gefunden

## running the test suite

* `docker-compose down -v`    deletes the database
* `docker-compose up -d`      6 services should be starting
* `./scripts/devel/prepare_selenium_container.sh`    workaround so that Chrome has access to sample data
* `docker exec -t otobo_web_1 bash -c "date ; hostname ; rm -f Kernel/Config/Files/ZZZAAuto.pm ; bin/docker/quick_setup.pl --db-password XXXX --http-port DD" `         replace password and port
* `docker stop otobo_daemon_1 ; docker exec -t otobo_web_1 bash -c " date ; hostname ; bin/docker/run_test_suite.sh" ; date ; docker start otobo_daemon_1`

## tracking progress

* `cd ~/devel/otobo_testing/otobo`
* `docker exec -t otobo_web_1 bash -c " date ; ls -l prove_*.out ; wc -l prove_*.out ; grep '^not ok ' prove_*.out | grep -v -c '# TODO'"`



















