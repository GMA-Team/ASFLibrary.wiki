# New folder

In this page, I will should how to new a  directory in SFTP devices, you need to complete three steps:

- Instantiate SFTP class to login
- Set login result deal function
- Set parameter to new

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

## New folder

If you want to upload file to the server, you can use `SFTP_Send()`, this function has four parameters.

```java
String newDirDirectory,String newDirDir, boolean isDeleteExist
```

| parameter       | type    | note                                                         |
| --------------- | ------- | ------------------------------------------------------------ |
| newDirDirectory | String  | the directory of file or directory which you want to new     |
| newDirDir       | String  | the name of file or directory which you want to new          |
| isDeleteExist   | boolean | decide if delete exist folder, if false, app will not delete folder if the targret existed. |

This is an example:

```java
sftp.SFTP_NewFolder("/home/cpi","TEST",false);
```
