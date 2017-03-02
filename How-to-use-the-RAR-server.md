#How to make requests to the RAR cluster

Basically we'll be using *another* separate server (I know). This is necessary because going forward because we want 2 clusters: One that is updating live, and another that is serving request, and we want to periodically switch them. This also simplifies the front-ends job because you will simply be making a request with the ticker and company short name. Also see [the README in the rar_orchestrator directory for specific RAR commands](https://github.com/evankozliner/Fruugal/tree/RAR-addition/rar_orchestrator).

You may run into issues running the server because you don't have the packages needed to run it installed. You'll probably need to do a `pip install flask` at the very least.

Descriptions still need filled into the RAR server. I'll handle that later. Also it returns emotions and published date.

`cd rar_orchestrator`

`python rar_live_server.py`

Any GET request to `localhost:5000/your_ticker_here/your_short_name_here` should yield a JSON response with better articles towards the top.

For example, a GET request for ticker amzn and amazon:

`curl -H "Accept: application/json" -H "Content-Type: application/json" -X GET localhost:5000/amzn/amazon`

Remember that if you want spaces they should be replaced with %20's like so: 
`curl -H "Accept: application/json" -H "Content-Type: application/json" -X GET localhost:5000/aal/american%20airlines`

```json
{
  "response": {
    "docs": [
      {
        "title": [
          "Amazon cloud sputters for hours, and a boatload of websites go offline"
        ], 
        "url": "https://arstechnica.com/information-technology/2017/02/amazon-cloud-sputters-for-hours-and-a-boatload-of-websites-go-offline/"
      }, 
      {
        "title": [
          "The massive AWS outage hurt 54 out of the top 100 internet retailers \u2014 but not Amazon"
        ], 
        "url": "http://www.businessinsider.com/aws-outage-hurt-internet-retailers-except-amazon-2017-3"
      }, 
      {
        "title": [
          "Amazon's cloud VP was on stage talking up AWS at the very moment it went crashing down"
        ], 
        "url": "http://www.businessinsider.com/amazon-vp-was-on-when-aws-went-down-2017-2"
      }, 
      {
        "title": [
          "10 books that famous CEOs loved reading"
        ], 
        "url": "http://www.businessinsider.com/favorite-books-of-ceos-elon-musk-bill-gates-2016-10"
      }, 
      {
        "title": [
          "These are the best coffee beans in the world, according to an executive of a popular coffee startup"
        ], 
        "url": "http://www.businessinsider.com/best-coffee-beans-in-the-world-ethiopia-2016-6"
      }, 
      {
        "title": [
          "Target shares dive on earnings outlook, price cut plans"
        ], 
        "url": "http://www.reuters.com/article/us-target-results-idUSKBN16719S"
      }, 
      {
        "title": [
          "Exxon touts growth potential with eye toward dividend"
        ], 
        "url": "http://www.reuters.com/article/us-exxon-mobil-meeting-idUSKBN1684MK"
      }, 
      {
        "title": [
          "Get up to half off a pair of Allen Edmonds dress shoes \u2014 and more of today's best deals"
        ], 
        "url": "http://www.businessinsider.com/deal-of-the-day-allen-edmonds-dress-shoe-sale-2017-3"
      }, 
      {
        "title": [
          "Samsung introduced 10 times as many phones as Apple last year, but its mobile division made half as much revenue"
        ], 
        "url": "http://www.businessinsider.com/samsung-vs-apple-galaxy-iphone-smartphone-revenue-chart-2017-2"
      }, 
      {
        "title": [
          "Instacart is raising $400M to deliver you groceries \u2014 as other on-demand startups die around it"
        ], 
        "url": "http://www.businessinsider.com/instacart-to-raise-400-million-from-sequoia-2017-3"
      }
    ], 
    "numFound": 34, 
    "start": 0
  }, 
  "responseHeader": {
    "QTime": 2, 
    "params": {
      "fl": "title,url,description", 
      "q": "(title:amzn OR title:amazon)^2 OR (body:amzn OR body:amazon)", 
      "wt": "json"
    }, 
    "status": 0
  }
}

```