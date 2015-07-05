# Debugging notes

* Human readable file size might be useful see <http://stackoverflow.com/questions/1094841/reusable-library-to-get-human-readable-version-of-file-size>
* Assuming **repo_sync** has been run without mirroring to populate local database, when rerun to download packages, can check what package is being worked on by the following:

`    while true; `
       `do ps uxa | grep curl | sed 's#.*downloads##g'|  cut -d'/' -f4 | head -1 | \ `
          `xargs repoutil --info | head -8 ; sleep 10 ; echo "***" ; done`

* Checking current curl process:

`find /var/folders -name '*curl*'`

This finds the temporary file on the system (in this case Mac OS X Yosemite specific) and then rework the following script appropriately:

    while true ; do 
           more /var/folders/y7/7wkspdgd47gdkb6n9zvssrwm0000gn/T/tmpiiEdd_/curl_temp ; sleep 5 ; done
