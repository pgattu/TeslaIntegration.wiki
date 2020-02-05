The following instructions will help you setup your Raspberry Pi to send emails using Gmail's free SMTP service.

* Setup your Gmail account to allow Raspberry Pi to send emails.  To do this, grant permissions to less secure apps to use your Gmail account.  If you don't want to do this on your main Gmail account, create a secondary Gmail account and grant access to less secure apps on your secondary account.
  * Go to your [Google Account](https://myaccount.google.com)
  * Click **Security** in the left menu.
  * Towards the bottom of the page, in the **Less secure app access** panel, click **Turn on access**.
  * Turn ON **Allow less secure apps**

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