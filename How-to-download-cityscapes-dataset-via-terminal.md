# How to download cityscapes dataset via terminal
To download the dataset the server check the authentication information of the cookie and confirm that the server is an authenticated user

### Step 1. User authentication 
Since it is authentication using cookie, it is necessary to acquire cookie first. This can also be done with `wget`! The command is as follows.

`wget --keep-session-cookies --save-cookies=cookies.txt --post-data 'username=YOUR_EMAIL&password=YOUR_PASSWORD&submit=Login' https://www.cityscapes-dataset.com/login/`

### Step 2: Download
`wget --load-cookies cookies.txt --content-disposition https://www.cityscapes-dataset.com/file-handling/?packageID=PACKAGE_ID`