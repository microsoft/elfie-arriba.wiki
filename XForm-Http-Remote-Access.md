The XForm.exe http server can serve remote requests.
**Make sure to do this only for data that anyone should have access to**; for user restricted access, host XForm in IIS.

To enable remote access, run elevated:

    netsh http add urlacl url="http://+:5073/" user="DOMAIN\USER"
    netsh advfirewall firewall add rule name="XForm 5073" dir=in action=allow protocol=TCP localport=5073 profile=domain

Afterward, 'XForm http' will detect it can bind the port for remote access and do so.

To disable remote access, run:

    netsh http delete urlacl url="http://+:5073/"
    netsh advfirewall firewall delete rule name="XForm 5073"