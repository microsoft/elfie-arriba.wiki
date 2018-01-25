The XForm.exe http server can serve remote requests.
**Make sure to do this only for data that anyone should have access to**; for user restricted access, host XForm in IIS.

To enable remote access, run elevated:

    netsh http add urlacl url="http://+:5073/" user="DOMAIN\USER"
    netsh advfirewall firewall add rule name="XForm 5073" dir=in action=allow protocol=TCP localport=5073