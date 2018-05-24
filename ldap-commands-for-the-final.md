             ldap=$(create server -f /path/to/file | awk ({print $5}))/tail
              look up ipaddress (getent host | grep ldap
             create server -f /path/to/file


LDAPIPADDRESS
sed -i "s/LDAPIPADDRESS/$ldap/" *.*