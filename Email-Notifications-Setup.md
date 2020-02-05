The following instructions will help you setup email on your Raspberry Pi using Gmail's SMTP service.

* Install `ssmtp` and `mailutils` packages on your Raspberry Pi using the following commands.
```
sudo apt-get update
sudo apt-get install ssmtp
sudo apt-get install mailutils
```

* Edit the file `/etc/ssmtp/ssmtp.conf` as superuser using your preferred text editor.  For example, `sudo nano /etc/ssmtp/ssmtp.conf`. Add the following at the bottom of the file and save the file.  Replace "your_email_address@gmail.com" and "my_password" with actual values.
```
mailhub=smtp.gmail.com:587
AuthUser=my_email_address@gmail.com
AuthPass=my_password
useSTARTTLS=YES
```

* Send a test email from the command line.
```
mailx -s "test email" my_email_address@gmail.com <<END
This is a test message.
END
```
