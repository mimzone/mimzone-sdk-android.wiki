# Introduction

## How to add the mim.zone SDK to your app

If your app contains an 'application' class, make the changes outlined below:

1. In YourApplication.java

```
YourApplication extends SDKApplication {

    // code

}
```
2. AndroidManifest.xml 
    Add `tools:replace="android:name"` line in application tag

```
<application
    android:name="your.package.YourApplication"
    ...
    ...
    ...
    tools:replace="android:name">

```

## Miner SDK implementation
** initialize sdk **
> tip: for better performance, init sdk inside a service instead of activity

- In 'onCreate' of Service (or activity) init SDK

```
@Override
    public void onCreate() {

		SDK sdk = SDK.getInstance();
		sdk.setWorkListener(this);
		sdk.setMimZoneServerUrl(""); // set server url
		sdk.init("api_key","secret", PowerState.Any, ConnectionType.Any);
}
```

- Inside YourService.java (or YourActivity.java) implement 'WorkListener'

```
public class YourService extends Service implements WorkListener {

    @Override
    public void onStarted() {
			// mining has been started
    }

    @Override
    public void onInitialized() {
			// SDK has been initialized successfully
			// and is ready for use sdk.start(time)
			if (sdk != null && sdk.isServiceReady()) {
				try {
				// start mining with
				// time == infinite,
				// mining level == High,
				// power state == Charging,
				// connection type == Any {Wireless or MobileData}
						sdk.start(Time.Infinite, WorkLevel.High, PowerState.Charging, ConnectionType.Any);

                    // alternatively, you can use
                    // 1. sdk.start(time)
                    // 2. sdk.start(time, miningLevel)
                } catch (SDKException sdkE) {
                    sdkE.printStackTrace();
                }
            }
    }

    @Override
    public void onProgress(int rate) {
			// mininig has started
    }

    @Override
    public void onCompleted(boolean interrupted) {
			// mining has been completed
			// @param interrupted true is interrupted from user,
			// false is interrupted from timer you set in start()
    }
}
```

###### Start / Stop miner anytime inside your code

- Start miner

```
		 // code ...
	  if (sdk != null && sdk.isServiceReady()) {
			try {
				sdk.start(time)
				 // or
				sdk.start(time, miningLevel)
				// or
				sdk.start(time, miningLevel, powerState, connectionType);
				// εδω ισως να βαλουμε links απο τις κλασεις που θα βαζει πχ. (MiningLevel.java)
                } catch (SDKException sdkE) {
                    sdkE.printStackTrace();
                }
            }
 // code ...
```

- Stop miner

```
			if (sdk != null) {
				sdk.stop();
			}
```




## **Optional** 

## **Important** 


###End
