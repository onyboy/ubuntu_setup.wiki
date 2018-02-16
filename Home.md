#! /bin/bash

sudo apt-get clean
sudo apt-get autoclean

echo > /dev/null | sudo tee /var/log/syslog.1
echo "syslog.1 has been cleared"
echo > /dev/null | sudo tee /var/log/kern.log
echo "kern.log has been cleared"
echo > /dev/null | sudo tee /var/log/syslog
echo "syslog has been cleared"
~                                