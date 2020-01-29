# Setup Raspberry Pi Emails to use Gmail SMTP
The below instructions walk you through configuring your Raspberry Pi to send emails using Gmail's SMTP service.

## Google account setting
1. Log in to your gmail account
1. Go to: Settings -> Accounts and Import -> Other Google Account settings
1. Go to: Personal info & privacy -> Account overview
1. Go to: Sign-in & security -> Connect apps & sites
1. Set option Allow less secure apps to ON

## Install SSMTP
`sudo apt-get install ssmtp`

Save original conf file
`sudo mv /etc/ssmtp/ssmtp.conf /etc/ssmtp/ssmtp.conf.bak`

Create new conf file (with vi, or some other text editor)...
`sudo vi /etc/ssmtp/ssmtp.conf`

... with the following content.

```
root=your_account@gmail.com
mailhub=smtp.gmail.com:587

FromLineOverride=YES
AuthUser=your_account@gmail.com
AuthPass=your_password
UseSTARTTLS=YES
UseTLS=YES

# Debug=Yes
`

## Secure conf file

```
sudo groupadd ssmtp
sudo chown :ssmtp /etc/ssmtp/ssmtp.conf
```

If you have error on this step like ''cannot access'' ... you must find ssmtp file and use that path: `sudo find / -name "ssmtp"`

```
sudo chown :ssmtp /usr/sbin/ssmtp
sudo chmod 640 /etc/ssmtp/ssmtp.conf
sudo chmod g+s /usr/sbin/ssmtp
```

## Sending mail from (only one) command line

```
echo "This is a test" | ssmtp recipient.address@some_domain.com
```

or

```
printf "To: recipient.address@some_domain.com\nFrom: RaspberryPi3\nSubject: Testing send mail from Raspberry\n\nThis is test. Best Regards!\n" | ssmtp -t
```

## Sending mail from file test.txt
Make a file with similar content:

```
To: recipient.address@some_domain.com
From: your_account@gmail.com
Subject: Testing send mail from Raspberry

This is test mail (body)

Best Regards!
```
