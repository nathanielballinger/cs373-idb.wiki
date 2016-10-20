##The Modern Web

The modern web, web 2.0. Words that are past around a lot but what do they really mean. A traditional website serves HTML directly from a server changing based on calls directly to the server. However, that has all changed since the advent of JavaScript. Now webistes are living breathing creatures that respond to your every move and react very quickly to everything you do. 

This revolution took another gaint leap forward with the advent of new technologies such as AngularJS and ReactJS. These technologies allow the websites to function mostly on their own without the intervention of the web server, except when data is needed. These technologies use javascript to control the flow, control, and animation of the website. For our website we faced a decision early on whether to use Flask as a method of serving the entire website, or use Angular for routing, and Flask mostly as an API and as a simple method of serving the index.html file. In the end we made the decision to route using Angular and we haven't looked back.



##AngularJS (The love-hate relationship)
![](https://devbattles.r.worldssl.net/images/upload/sand/2015-09/1443090213.jpg)

When our website is called, Flask serves the initial index.html file, but after that Angular takes care of everything. This means that essentially our entire website is housed in the index.html file, as flask is not giving the user any more files, and Angular does not have the power to get more html files from the server. Angular uses Javascript to route by switching out the html being displayed to give the appearance of switching web pages while actually staying on the same HTML file. 

```javascript
myApp.config(['$routeProvider',
     function($routeProvider) {
         $routeProvider.
             when('/', {
                 templateUrl: '../static/partials/splash.html',
             }).
             when('/about', {
                 templateUrl: '../static/partials/about.html',
             }).
             when('/games', {
                 templateUrl: '../static/partials/games.html',
                 controller: 'gamesCtrl'
             }).
             when('/platforms', {
                 templateUrl: '../static/partials/platforms.html',
                 controller: 'platformsCtrl',
             }).
             when('/characters', {
                 templateUrl: '../static/partials/characters.html',
                 controller: 'charactersCtrl',
             }).
             when('/game/:id', {
                 templateUrl: '../static/partials/game.html',
                 controller: 'gameCtrl',
             }).
             when('/character/:id', {
                 templateUrl: '../static/partials/character.html',
                 controller: 'characterCtrl',
             }).
             when('/platform/:id', {
                 templateUrl: '../static/partials/platform.html',
                 controller: 'platformCtrl',
             }).
             otherwise({
                 redirectTo: '/'
             });
    }]);
```
The code above is the router. Angular accesses the url to figure out which webpage is being fetched and our application makes decision based on that url. The next step when a URL is called is the associated controller. Let's take for example `platforms`. Platforms is tied to a controller platformsCtrl which is Angular's method of binding data to the HTML file. 

```javascript
myApp.controller('platformsCtrl', function($scope, $http){

    $http.get("/getPlatformTable")
    .then(function (response) {
        $scope.platforms = response.data;
        console.log($scope.platforms)
    })

    $scope.info = {};


    $scope.init = function() {
        console.log("Hello World from platforms");
    }
})
```