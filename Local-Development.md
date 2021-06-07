This page contains notes on how to set up a local development environment. This includes how to run the test suite.

# Create a regular installation

Creating a regular installation assures that the requirements are met. Follow the instructions from https://doc.otobo.org/manual/installation/stable/en/content/index.html up to step 9, the initial login. 

# Switch to a devel installation

In the commands we use the branch **rel-10_1**, but any other branch should work the same way. The OS is Ubuntu 20.04. Assuming that git has already been set up.

* `mkdir ~/devel/OTOBO`
* `cd !$`
* `git clone https://github.com/RotherOSS/otobo`
* `cd ~/devel/OTOBO/otobo`
* `git checkout rel-10_1`
* `sudo service apache2 stop`
* `sudo bin/otobo.SetPermissions.pl --otobo-user=$USER`  for development I want to avoid having to switch to _otobo_
* `rm Kernel/Config/Files/ZZZ*.pm`
* `cp Kernel/Config.pm.dist Kernel/Config.pm`
* `cd /opt`
* `sudo rm -rf otobo`   **ATTENTION: is important date deleted?**  Should be fine when /opt/otobo already is a symlink.
* `sudo ln -s ~/devel/OTOBO/otobo`
* `sudo rm /etc/apache2/sites-enabled/zzz_otobo.conf /etc/apache2/sites-available/zzz_otobo.conf`  **ATTENTION: is important date deleted?**
* `cd /etc/apache2/sites-available`
* `sudo ln -s ~/devel/OTOBO/otobo/scripts/apache2-httpd.include.conf zzz_otobo.conf`
* `sudo a2ensite zzz_otobo.conf`
* `mysql -u  root -p -e "drop database otobo"`   **ATTENTION: is important date deleted?**
* `mysql -u  root -p -e "drop user otobo@localhost"`  **ATTENTION: is important date deleted?**
* `sudo service apache2 start`
* `cd ~/devel/OTOBO/otobo`
* `bin/docker/quick_install.pl`   unless installer.pl should be tested, the script is not really Docker specific
* Try initial login based on the output.

# Launch and setup Chrome

TODO

`# The webbrowser needs some sample files for running the tests.`

`# copy the needed files from the web container`
`mkdir -p tmp/scripts/test`
`docker cp otobo_web_1:/opt/otobo/scripts/test/sample tmp/scripts/test`

`# create the target dir in the selenium container`
`docker exec otobo_selenium-chrome_1 sudo mkdir /opt/otobo`
`docker exec otobo_selenium-chrome_1 sudo chown seluser:seluser /opt/otobo`

`# copy the files`
`docker cp tmp/scripts otobo_selenium-chrome_1:/opt/otobo`

`# make sure that the copied files are readable by seluser`
`docker exec otobo_selenium-chrome_1 sudo chown -R seluser:seluser /opt/otobo`

`# clean up`
`rm -rf tmp`

# run the test suite

* `bin/docker/run_test_suite.sh`  script is not really Docker specific






