# CORS

[CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) is an HTTP-header based security mechanism that defines who’s allowed to interact with your API. CORS is built into all modern web browsers, so in this case the “client” is a front-end of the application.

### Mobile Application
For resource sharing I.E. API calls and forecasts; the gem
`gem 'rack-cors', require: 'rack/cors'`
was added to mange secure communications.

GEM: https://github.com/cyu/rack-cors

### How Does CORS Work?
In short, [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) is an HTTP-header based security mechanism that defines who’s allowed to interact with your API. CORS is built into all modern web browsers, so in this case the “client” is a front-end of the application.

In the most simple scenario, CORS will block all requests from a different origin than your API. “Origin” in this case is the combination of protocol, domain, and port. If any of these three will be different between the front end and your Rails application, then CORS won’t allow the client to connect to the API.

Source: https://www.stackhawk.com/blog/rails-cors-guide/