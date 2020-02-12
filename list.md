# List

In this page, I will should how to list file information in SFTP devices, you need to complete four steps:

- Instantiate SFTP class to login
- Set login result deal function
- Set list result value deal function
- Set upload parameter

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

## List result

The result of the list operation will be saved in a Vector<?>, you must overide a function in class `ListResultDealUtils` named `dealListResult`:

Printting all data in vector for example:

```java
sftp.setListResultDeal(new ListResultDealUtils(){
    @Override
    public void dealListResult(Vector<?> result){
        Enumeration<?> elements = result.elements();
        while (elements.hasMoreElements()) {
            System.out.println(elements.nextElement());
        }
    }
});
```

## List

If you want to upload file to the server, you can use `SFTP_Send()`, this function has four parameters.

```java
String listDirectory
```

| parameter     | type   | note                                             |
| ------------- | ------ | ------------------------------------------------ |
| listDirectory | String | the directory you want to execute list operation |

This is an example:

```java
sftp.SFTP_List("/home/cpi");
```

