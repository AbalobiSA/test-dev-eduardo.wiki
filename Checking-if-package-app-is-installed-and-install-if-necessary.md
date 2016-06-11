### Checking if package/app is installed and install if necessary

In the following examples we shall show you how to check if an app is 
installed and if necessary request the user to install the missing 
application. In the following example we check if package with the name
`com.kolomajr.app1` is installed on the device. If it is not it will then
launch the application installer and request the user to install the app.

**NB:** It should be noted that this example the missing package apk is 
located in the calling application's `assets` folder. The apk is copied to
the device's storage and then it is opened for installation.

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    @Override
    protected void onResume() {
        super.onResume();
        boolean installed = isPackageInstalled("com.kolomajr.app1");
        if(!installed){
            installApp1();
        }
    }

    /**
    * Checks whether the provided package is installed
    * @param packageName the package name being queried
    * @return true if package is installed, false otherwise
    */
    private boolean isPackageInstalled(String packageName) {
        List<ApplicationInfo> packages = getPackageManager()
                .getInstalledApplications(
                        PackageManager.COMPONENT_ENABLED_STATE_DEFAULT);

        for (ApplicationInfo info : packages){
            if(info.packageName.equals(packageName))
                return true;
        }
        return false;
    }

    /**
    * Copies apk file `app-debug-app1.apk` from the `assets` folder
    * to the the device's storage and launches the install process
    * for the user to confirm.
    */
    private void installApp1() {
        AssetManager assetManager = getAssets();

        InputStream in;
        OutputStream out;

        try {
            in = assetManager.open("app-debug-app1.apk");
            String filepath = getExternalFilesDir(null).getPath()+"/app-debug-app1.apk";
            Log.d(TAG, filepath);
            out = new FileOutputStream(filepath);
            byte [] buffer = new byte[1024];

            int read;
            while ((read = in.read(buffer)) != -1){
                out.write(buffer, 0, read);
            }

            in.close();

            out.flush();
            out.close();

            Intent intent = new Intent(Intent.ACTION_VIEW);
            Uri uri = Uri.fromFile(new File(filepath));
            intent.setDataAndType(uri, "application/vnd.android.package-archive");
            startActivity(intent);
        }catch (IOException e){
            Log.d(TAG, "file io exception");
            e.printStackTrace();
        }
    }
}
```

In the above example the missing apk is copied from the calling application's
`assets` folder and then installs it, however this requires that the missing 
application apk is bundled with the calling application which can greatly 
inflate the size of your final apk. Consequently this is not advised practice,
and should be avoided. 

Alternatively you can launch an intent and direct the user to the app's page 
on the the Google Play Store or to a web page where the user can download 
the apk. Below we show 2 ways to launch intents.

#### Launch intent to web page
The below example launches an intent which directs the user to a webpage on
the device's browser. The user could potentially 

```java
startActivity(new Intent(Intent.ACTION_VIEW, 
        Uri.parse("https://www.url-to-open.here")));
```

#### Launch intent to Google Play Store
The below example launches an intent to the missing application's 
Google Play Store page. The user can then install the application directly
from the Play Store.

**NB:** The `try-catch` block is used to ensure if the user does not have
the Google Play Store installed, they are directed to the corresponding
webpage on the Google Play Store website.
```java
final String appPackageName = "com.kolomajr.app1"; 
try {
    startActivity(new Intent(Intent.ACTION_VIEW, 
            Uri.parse("market://details?id=" + appPackageName)));
} catch (android.content.ActivityNotFoundException anfe) {
    startActivity(new Intent(Intent.ACTION_VIEW, 
            Uri.parse("https://play.google.com/store/apps/details?id=" + appPackageName)));
}
```