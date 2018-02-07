## Adding the mim.zone SDK to your app

Enable multidex in your `build.gradle` file:
```Gradle
android {
    defaultConfig {
	// code...
	multiDexEnabled true
    }
    // code...
    compileOptions {
	sourceCompatibility JavaVersion.VERSION_1_8
	targetCompatibility JavaVersion.VERSION_1_8
    }
}
    dependencies {
    // code...
    implementation project(':sdk_name')
}

```

If your app contains an 'application' class, make the changes outlined below:

1. In the `YourApplication.java` file of your project:

```Java
public class YourApplication extends SDKApplication {
    // code...
}
```
2. In your `AndroidManifest.xml` file, add the `tools:replace="android:name"` line in the application tag

```XML
<application
    android:name="your.package.YourApplication"
    ...
    ...
    ...
    tools:replace="android:name">
```

## Initializing the SDK

> TIP: for better performance, initialize the SDK inside a service instead of an activity

- In the `onCreate()` function of a service (or an activity):

```Java
@Override
public void onCreate() {
    SDK sdk = SDK.getInstance();
    sdk.setWorkListener(this);
    sdk.init("api_key","secret", PowerState.Any, ConnectionType.Any);
}
```

- Inside `YourService.java` (or `YourActivity.java`) implement `WorkListener`

```Java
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

## Starting/Stopping the miner

- **Start the miner**

```Java
// code...
if (sdk != null && sdk.isServiceReady()) {
    try {
        sdk.start(time)
	// or
	sdk.start(time, miningLevel)
	// or
	sdk.start(time, miningLevel, powerState, connectionType);
    } catch (SDKException sdkE) {
        sdkE.printStackTrace();
    }
}
// code...
```

- **Stop the miner**

```Java
if (sdk != null) {
    sdk.stop();
}
```


## **Optional** 

## **Important** 

