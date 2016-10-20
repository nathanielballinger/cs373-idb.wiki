#The Modern Web

The modern web, web 2.0. Words that are passed around a lot...but what do they really mean? A traditional website serves HTML directly from a server changing based on calls directly to the server. However, that has all changed since the advent of JavaScript. Now websites are living breathing creatures that respond to your every move and react very quickly to everything you do. 

This revolution took another giant leap forward with the advent of new technologies such as AngularJS and ReactJS. These technologies allow the websites to function mostly on their own without the intervention of the web server, except when data is needed. These technologies use javascript to control the flow, control, and animation of the website. For our website we faced a decision early on whether to use Flask as a method of serving the entire website, or use Angular for routing, and Flask mostly as an API and as a simple method of serving the index.html file. In the end we made the decision to route using Angular and we haven't looked back.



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
The code above is the router. Angular accesses the url to figure out which webpage is being fetched and our application makes decision based on that url. The next step when a URL is called is the associated controller. Let's take for example `platforms`. Platforms is tied to a controller platformsCtrl which is Angular's method of binding data to the HTML file. Below is the controller:

```javascript
myApp.controller('platformsCtrl', function($scope, $http){

    $http.get("/getPlatformTable")
    .then(function (response) {
        $scope.platforms = response.data;
        console.log($scope.platforms)
    })

})
```
The controller upon being called, which happens when the web page is visited, makes an API call to our server for the list of all platforms and attaches it to the `$scope.platforms` variable. `$scope` is one of the most important aspects of Angular and allows our HTML file to access the data we have just brought back through the controller. The next step is to look at how this takes place in the html

```html
<div data-ng-controller="platformsCtrl" data-ng-init="init()" class="container">
    <h1 align="center">Platforms</h1>
    <table class="table table-striped">
        <thead>
            <tr>
                <th>#</th>
                <td>Name</td>
                <td>Release Date</td>
                <td>Company</td>
                <td>Starting Price</td>
                <td>Abbreviation</td>
            </tr>            
        </thead>
        <tbody>
            <tr ng-repeat="x in platforms track by $index">
                <td>{{$index + 1}}</td>
                <td><a href="/#/platform/{{+x.id}}">{{ x.name }}</a></td>
                <td>{{ x.release_date }}</td>
                <td>{{ x.company.name }}</td>
                <td>{{ x.original_price }}</td>
                <td>{{ x.abbreviation }}</td>
            </tr>
        </tbody>

    </table>
</div>
```
Now that we have our controller for the page, our HTML ties into the controller and we are able to use the variable that we created earlier with the data we gathered from our backend. Any code within {{}} represents Angular code. ng-repeat is another angular concept which allows us to display recurring HTML for each item in the list, in this case the list of platforms. 

##Flask (Our Restful API)
![](http://flask.pocoo.org/static/logo/flask.png)

Now that we have covered the front-end and Angular we will quickly touch on Flask. In the beginning stages of our website we were worried that flask would be used only once during the life of the website, and that was to serve index.html, however we soon realized that we would need to also use it as a restful API to accept requests from our front end(Angular). This setup wound up working out very well. Javascript has amazing potential, but one very large issue with it is CORS(Cross-Origin Request Sharing). Anyone who has done a lot of website development has come across CORS. CORS occurs when you try to make an AJAX request from your website to a separate server. If you own the server then there are work arounds but they are finicky at best. By having all of our requests be "local" we are minimizing time as well as bypassing CORS.  