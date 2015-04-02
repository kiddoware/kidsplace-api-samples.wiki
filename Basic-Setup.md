Basic Setup

Step by step installation of the Kids Place library in an existing application project, with the simplest settings:

1. Download the Kids Place library http://www.kiddoware.com/apk/kidsplace_sdk.jar
1. Open your Eclipse project
1. Create a libs folder in your project
* Add the kidsplace_sdk_1.0.jar from your download directory in the libs folder
Add following code in your activity from where you want to invoke Kids Place API
Import Kids Place library
   import com.kiddoware.kidsplace.sdk.KPUtility;
Add following code in onCreate Method of your activity
KPUtility.handleKPIntegration(this, KPUtility.GOOGLE_MARKET);
For sample source code for simple integration please refer simple project code: https://github.com/kiddoware/kidsplace-api-samples/tree/master/samples/simple

For advanced integration please see Advanced Usage Guide: https://github.com/kiddoware/kidsplace-api-samples/wiki/Advanced-Usage