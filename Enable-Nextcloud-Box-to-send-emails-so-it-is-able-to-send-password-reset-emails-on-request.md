The following applies at least to Nextcloud 11.0.3 (stable).

If the email server has not been configured on the Nextcloud Box, the feature for sending a password reset email will not work. It is not sufficient for a user to have provided their email address "for password recovery and notifications" in their Personal section.

Although entering a wrong password and clicking on  
"Wrong password. Reset it?"  
will, if the user has provided their email address, result in the message:  
"The link to reset your password has been sent to your email ...",  
this can be misleading because if no one with administrator privileges has visited Admin, Additional settings and configured the email server (by making appropriate settings in the form under the heading "Email server") no such password reset email will be received.

The following settings worked for me:

Send mode: SMTP  
Encryption: None  
From address: [email address from which emails are to be sent]  
Authentication method: None  
Authentication required: [Box left unchecked]  
Server address: [Server used by own ISP for outgoing emails; Google search for: [ISP name] email settings, if not known]  
Port: [Worked even if left blank but my ISP did specify a recommended port].

Sensibly, the link in the password reset email will expire after an interval or if critical information has been changed. This and other security information is documented at  
https://help.nextcloud.com/t/nextcloud-11-delivers-verified-security-improvements/6075.  
If the link has expired, the message  
"Couldn't reset password because the token is invalid"  
is displayed.