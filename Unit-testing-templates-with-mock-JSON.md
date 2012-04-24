

One of the benefits of client-side template such as dust.js is the ability to completely unit test the views with mock json fixtures.

So here is a simple thing we do.

1. create a template for an app/page
2. every template has its associated json file with 

Mock Json
----------

     {
      _1 : {
       "tags": [],
       "likes": ["moe", "larry", "curly", "shemp"]
      }
     },

      {
      _2 : {
       "tags": ['java','js'],
       "likes": ["cooking", "tennis", "surfing", "music"]
      }
     }
