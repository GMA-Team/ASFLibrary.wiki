# Delete

In this page, I will should how to delete a file or directory in SFTP devices, you need to complete three steps:

- Instantiate SFTP class to login
- Set login result deal function
- Set delete parameter

## Login

If you want to login in SFTP serves, you should get username, password, host, port. The default value of SFTP's port is 22, other values you can get from the SFTP server.

After get four login parameter we need, you can instantiate SFTP class to get ready to login.

```java
SFTP sftp  = new SFTP(username, password, host, port);
```

This code will set login parameter, when we need to login, those parameter will be used.

## Login result

Not every time, the application can gets correct information to login, so you need to specify method in order to deal with the login result: success or fail.

You can override the function `dealLoginResult` to achieve that:

```java
sftp.setLoginDeal(new LoginDealUtils(){
    @Override
    public void  dealLoginResult(boolean result){
		//put your code here to deal result           
    }
});
```

When the application finished login,  the function which you have override will be executed.

## Delete

If you want to upload file to the server, you can use `SFTP_Send()`, this function has four parameters.

```java
String deleteDirectory, String deleteFile
```

| parameter       | type   | note                                                        |
| --------------- | ------ | ----------------------------------------------------------- |
| deleteDirectory | String | the directory of file or directory which you want to delete |
| deleteFile      | String | the name of file or directory which you want to delete      |

This is an example:

```java
sftp.SFTP_Delete("/home/cpi","client.py");
```

PS:  The name of the file in the path  must  end with .*(suffix name).