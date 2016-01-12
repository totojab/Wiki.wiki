Ionic
=====
Ionic est un framework front-end pour développer des applications mobiles hybrides avec des technologies web.

##Links
http://ionicframework.com/docs/
http://ionicons.com/

##Start with ionic

**Installtion** : ```npm install -g cordova ios-sim ionic```

To run a specific device type  
```bash
ionic emulate ios --target="iPhone-4s"
ionic emulate ios --target="iPhone-4"
ionic emulate ios --target="iPhone-5s"
ionic emulate ios --target="iPhone-6"
ionic emulate ios --target="iPhone-6-Plus"
ionic emulate ios --target="iPad-2"
ionic emulate ios --target="iPad-Retina"
ionic emulate ios --target="iPad-Air"
```


## Simple page
```html
<ion-header-bar class="bar-positive">
   <h1 class="title">Hello World</h1>
   <button class="button button-clear" ng-click="refresh()">
      <i class="icon ion-refresh"></i>
   </button>
</ion-header-bar>

<ion-content>
   <h1>Hello</h1>
</ion-content>

<ion-footer-bar class="bar-assertive">
   <h1 class="title">Footer</h1>
</ion-footer-bar>
```

##Update bypassing Apple

Here's a small tutorial to get dev push working with ionic. It has very similar steps to the Ionic.io platform readme with some ionic.io push code for testing. After having installed a yo mcfly project:

1. yo mcfly:myapp --mobile
2. log into https://apps.ionic.io and create "new app"
3. from the new app created you take the ID (found in the first page), the key (found in settingsOfApp/keys) and name
4. type the above in the file "gulp_tasks/common/constants.js" in section "ionic->app", if you want development push in desktop browser also add "dev_push: true"
5. login with : ionic login
5. run "gulp ionic:platformcopy --target=myapp"
6. uncomment the require('./ionic.io.bundle.min.js'); in client/scripts/main<targetsuffix>.js:14 as well as the module dependency for 'ionic.service.core' that follows it
7. comment out the script include of cordova.js in client/index<targetsuffix>.html:22, since the ionic.io.bundle.min.js
8. to get dev token from ionic.io you can for example add the following code after $ionicPlatform.ready(function() {  in main.js
<pre>
	Ionic.io();

    var push = new Ionic.Push({});
    push.register(function(token) {
      // Log out your device token (Save this!)
      console.log("Got Token:",token.token);
    });
</pre>
9. run "gulp browsersync --target myapp"
You should see a console.log of your token if everything is ok. Pretty much like:
<pre>
Ionic Core: init
Ionic Core: searching for cordova.js
Ionic Core: attempting to mock plugins
Ionic Push: register
Ionic Push (dev): registered with development push service
Got Token: DEV-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
</pre>
10. Now you can try to send a dev push from ionic control panel by using the dev token: in Push/"want to send a one-time notification?"
If push worked you get a console.log <pre>"Ionic Push (dev): Ionic Push: Development Push received. Development pushes will not contain payload data."</pre>

## Useful
Connect your iPhone to your computer via USB. Unlock it.  
```bash
gulp cordova:run
cordova run ios --device
```