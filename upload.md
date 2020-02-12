# Upload

In this page, I will should how to upload file from Android Phone to SFTP devices, you need to complete four steps:

- Instantiate SFTP class to login
- Set transfer progress monitor
- Set login result
- Set upload parameter
- Deal with login error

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

## Progress Monitor

When the app transfer data, we need to know the stage of the current transmission, and how much of the data which is transferred. 

You can use the function: `setSendProgressMonitor` or `setGetProgressMonitor` to specify what to do at each stage when app send or get data. In the function, you should new a `ProgressMonitorUtils` object, the parameter is the precision of the monitor flash.

In those function, you can override the parents class's function: `dealProgressData`

```java
sftp.setGetProgressMonitor(new ProgressMonitorUtils(500){
	@Override
    public void dealProgressData(String stage, String action, double percent, double transfered){
        // put deal code here
    }
});
```

In data transfer progress, there are five stages:

| stage      | access code               | note                                         |
| :--------- | :------------------------ | :------------------------------------------- |
| start      | ProgressPeriod.START      | the transmission thread start                |
| run        | ProgressPeriod.RUN        | the transmission thread run                  |
| inProgress | ProgressPeriod.inPROGRESS | can get transferred data and it's proportion |
| stop       | ProgressPeriod.STOP       | the transmission thread stop                 |
| end        | ProgressPeriod.END        | the transmission thread end                  |

In stage start, there are two actions:

| action | access code                      | note                                           |
| ------ | -------------------------------- | ---------------------------------------------- |
| try    | ProgressPeriod.START_ACTION.TRY  | the action do before thread start              |
| done   | ProgressPeriod.START_ACTION.DONE | the action do after start stage of thread done |

In stage run, there are four actions:

| action | access code                     | note                                      |
| ------ | ------------------------------- | ----------------------------------------- |
| in     | ProgressPeriod.RUN_ACTION.IN    | the action do before thread run           |
| bytes  | ProgressPeriod.RUN_ACTION.BYTES | can get transferred data                  |
| done   | ProgressPeriod.RUN_ACTION.DONE  | the action do when thread run stage done  |
| exit   | ProgressPeriod.RUN_ACTION.EXIT  | the action do when thread run stage exits |

In stage inProgress, there are two actions:

| action  | access code                              | note                                  |
| ------- | ---------------------------------------- | ------------------------------------- |
| percent | ProgressPeriod.inPROGRESS_ACTION.PERCENT | can get transferred data's proportion |
| empty   | ProgressPeriod.inPROGRESS_ACTION.EMPTY   | if the file size is  zero, will do it |

In stage stop, there are two actions:

| action | access code                     | note                                   |
| ------ | ------------------------------- | -------------------------------------- |
| try    | ProgressPeriod.STOP_ACTION.TRY  | the action do before thread stop stage |
| done   | ProgressPeriod.STOP_ACTION.DONE | the action do after stop thread done   |

In stage end, there are no action.

There is a default progress monitor, you can use  
```java
sftp.setGetProgressMonitor(new ProgressMonitorUtils(500){
	@Override
    public void dealProgressData(String stage, String action, double percent, double transfered){  
        this.dealProgressDataDefault(stage,action,percent,transfered);
    }
});
```

to use it in the overridden progress monitor, this default monitor can print  every result during data transmission according to the precision you set.

## Upload

If you want to upload file to the server, you can use `SFTP_Send()`, this function has four parameters.

```
InputStream fileStream, String fileName, String filePath,  String directory
```

| parameter  | type        | note                                                     |
| ---------- | ----------- | -------------------------------------------------------- |
| fileStream | InputStream | the InputStream of upload file, can get from Uri value   |
| fileName   | String      | the name of the file you want to send                    |
| filePath   | String      | the target path in server                                |
| directory  | String      | the directory  you want to save the file in the filePath |

This is an example:

```java
sftp.SFTP_Send(fileStream,fileName,"/home/cpi","");
```

the fileStream and fileName can be got from file Uri value.
