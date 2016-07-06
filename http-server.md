
 Import required modules − We use require directive to load a Node.js module.

Create server − A server which will listen to client's request similar to Apache HTTP Server. 

Read request and return response − server created in earlier step will read HTTP request made by client which can be a browser or console and return the response.


require(): load a module called 'http'
{code}
using original node js:
var http = require("http");
http.createServer(function (request, response) {    
// Send the HTTP header    
// HTTP Status: 200 : OK    
// Content Type: text/plain    
response.writeHead(200, {'Content-Type': 'text/plain'});    // Send the response body as "Hello World"    response.end('Hello World\n');}).listen(8081);// Console will print the messageconsole.log('Server running at http://127.0.0.1:8081/');


using express framework:
var express = require('express');// import another js file in expressvar service = require('./service');var app = express();// include static files in expressapp.use(express.static('attack'));// Add headers, enable ajax requestapp.use(function (req, res, next) {    // Website you wish to allow to connect    res.setHeader('Access-Control-Allow-Origin', '*');    // Request methods you wish to allow    res.setHeader('Access-Control-Allow-Methods', 'GET, POST, OPTIONS, PUT, PATCH, DELETE');    // Request headers you wish to allow    res.setHeader('Access-Control-Allow-Headers', 'X-Requested-With,content-type');    // Set to true if you need the website to include cookies in the requests sent    // to the API (e.g. in case you use sessions)    res.setHeader('Access-Control-Allow-Credentials', true);    // Pass to next layer of middleware    next();});// map home webpage to a fileapp.get('/', function (req, res) {    res.sendfile("attack/attack.html");});
// map a request to a functionapp.get('/read_config', function (req, res) {   var result= ""   res.send(result);});

{code}





