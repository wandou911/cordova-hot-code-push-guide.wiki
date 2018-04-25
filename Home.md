Welcome to the cordova-hot-code-push-guide wiki!

hot patch 实用

cordova create hotpatch com.hand.hotpatch hotpatch

cordova plugin add ./local_plugins/com.handmobile.cordovaplugin.hotpatch/

cordova plugin add cordova-plugin-zip

hotpatch.updateNewVersion("https://s3.us-east-2.amazonaws.com/elasticbeanstalk-us-east-2-237628022646/hcp/www.zip");