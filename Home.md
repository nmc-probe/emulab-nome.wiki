# Tracking Upstream Emulab Stable

```
git clone git@github.com:nmc-probe/emulab-nome.git
```

Then merge in changes from the upstream stable git repo:

```
cd emulab-nome
git remote add upstream https://gitlab.flux.utah.edu/emulab/emulab-stable.git
git checkout master
git fetch upstream
git merge upstream/master
```

The changes that need to be merged should be confined to the www/ subdirectory.

# Differences from Emulab Stable

## cluster_status.php

Provides the number of up, down, free, unknown and total nodes in json format </td> 

## newproject.php3

Changed to disallow new project creation on Nome and points the user to portal.nmc-probe.org for new project creation.

## nmc-logo.jpg lanl.jpg irhpitlogo.jpg PDL-logo.jpg ISTI-logo.jpg CMU_logo.jpg

PRObE, NMC, CMU and LANL specific logos 

## index.php3

Add some Nome / NMC specific language

## index-nonmain.html

Added PRObE links

## overlay.nome.png fancy-header-nome.png fancy-sheader-nome.png

Not used anywhere, but somebody added them at some point, so here they are. 

## newgroup.php3

Redirect users to create new groups at https://portal.nmc-probe.org/newgroup.php3

## tbreport.php3

Testbed reports. Does not exist in standard Emulab

## menu.php3

Removed button for requesting a new account

## joinproject.php3

Redirect users to join projects at https://portal.nmc-probe.org/joinproject.php3

## currentusage_dynamic.php3

This is a symlink to currentusage.php3. If you set up a cronjob as follows:

```
0 * * * */10 /usr/local/bin/curl -s https://nome.nmc-probe.org/currentusage_dynamic.php3 > /usr/testbed/www/currentusage.php3
```

Then the current usage that is displayed on each page will be updated every 10 minutes, as opposed to every time a page is accessed.

## nome.conf

This is the defs file for building Emulab on Nome

## local/

This is a directory with some reporting scripts written by Chuck Cranor at CMU.

# Reporting

```local/*``` contains a set of scripts for testbed reporting.

Copy those into ```/usr/testbed/local```

Example usage:

```
cd /usr/testbed/local
./testbed-report -e - -f useuser 2015-07-01 2016-07-01 
```

To get a CSV, pipe that output thru

```
sed -e "s/\./\ /" /tmp/user-pnode-usage | awk '{print $1 "," $2 "," $3}' > user-pnode-usage.csv
```

