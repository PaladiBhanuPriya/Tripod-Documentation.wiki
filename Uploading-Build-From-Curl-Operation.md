How to Upload Build from Portal
===============================
Pre-requisites
^^^^^^^^^^^^^^
1. User Account(`Sign-Up <http://www.google.com>`_)
2. `Sign-in <http://www.google.com>`_

3. `How to Create Project <http://www.google.com>`_

4. `How to Create Environment <http://www.google.com>`_

You can upload build from terminal using Curl operation. 

curl -v -X POST -F 'metaData={"key": "gaWmB1DhMGziMWsorPt2Za84aPOcKSPYzHGzmeYU95m6gaUzHps3ZeYgMPWD8rFd" , "releaseNotes" : "First ios build All these are release notes. ", "buildNumber" : 4321}' -F "file=@/Users/GD/ionic-public-jobsitesupport/platforms/ios/build/device/JobsiteManager.ipa" http://demo01.gendevs.com/tripod-backend/rest/builds

This curl command use to post the apk or ipa file to the builds web service basing on the access key of the app with build number, release notes. The access key of the app can get from settings of that application (Settings doc). Using access key of that app environment build will upload to that app without any fail. apk or ipa file path should give at 'file' in the curl operation. After build uploading, a response will display as build uploaded successfully.

.. image:: https://github.com/PaladiBhanuPriya/Tripod-Documentation/raw/master/Directory/Curl_operation.jpg


You will land in Insights of the application by default tapping on any app from the list. Tap on Builds section in the top bar to redirect to uploading build.
After build uploading from curl operation, refresh the builds page in the portal to get updated build in the list.