##The Modern Web

The modern web, web 2.0. Words that are past around a lot but what do they really mean. A traditional website serves HTML directly from a server changing based on calls directly to the server. However, that has all changed since the advent of JavaScript. Now webistes are living breathing creatures that respond to your every move and react very quickly to everything you do. 

This revolution took another gaint leap forward with the advent of new technologies such as AngularJS and ReactJS. These technologies allow the websites to function mostly on their own without the intervention of the web server, except when data is needed. These technologies use javascript to control the flow, control, and animation of the website. For our website we faced a decision early on whether to use Flask as a method of serving the entire website, or use Angular for routing, and Flask mostly as an API and as a simple method of serving the index.html file. In the end we made the decision to route using Angular and we haven't looked back.



##AngularJS (The love-hate relationship)
![Angular Image](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwjrtdi30enPAhVCOiYKHcYSAnoQjRwIBw&url=https%3A%2F%2Fwww.devbattles.com%2Fen%2Fsand%2Fpost-1804-Top_10_developer_mistakes_on_AngularJS&psig=AFQjCNFidbPUHY_4Q8WGeDapimACTEGXfg&ust=1477061543179599)

When our website is called, Flask serves the initial index.html file, but after that Angular takes care of everything. This means that essentially our entire website is housed in the index.html file, as flask is not giving the user any more files, and Angular does not have the power to get more html files from the server. Angular uses Javascript to route by switching out the html being displayed to give the appearance of switching web pages while actually staying on the same HTML file. 
