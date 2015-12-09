**Installing Dependencies**

Just install the following packages on your Linux:

`apt-get install sendEmail lm-sensors`

Now run the following command to configure your sensors, if he did not know the lm-sensors settings, just answer YES to all questions:

`sensors-detect`

**Installing the TempAlert**

Just download and unzip the desired installation folder:

[Download Here](https://github.com/ClicSistemas/TempAlert/archive/master.zip)

**Configuring**

Now we have to set up, first edited the run.sh file and changed the path in the INSTALL_DIR variable to the path where the TempAlert was extracted:

`#!/bin/sh

INSTALL_DIR="MY_TEMPALERT_PATH_HERE"`

Now just set the config.cfg file, see the Configuration Wiki page for more information

**Configuring the Crontab**

For the monitor to be run periodically, just add a line in contrab:

`5 * * * * /MY_INSTALL_PATH/run.sh > /var/log/TempAlert.log`

To test simply execute the run.sh file:
`bash run.sh`
