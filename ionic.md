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

