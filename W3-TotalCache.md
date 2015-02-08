# W3 TotalCache

When using the w3 TotalCache plugin with Levi's GranFondo, there was a long period of time when I couldn't figure out why the Shopify plugin wasn't updating the store's contents when we updated the actual store. A plugin was supposed to be pulling data from the store on a cache-timeout basis. But after the time had passed, no new data was pulled. The issue turned out to be related to W3 Total Cache's default setting of caching headers being sent to the browser.

** THE SOLUTION **  
Setting "no-cache" on Browser Cache / Cache Control Policy for CSS and JS fixes the problem for javascript (and JSON) data that needs to be frequently updated from the server.