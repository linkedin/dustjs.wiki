
One of the benefits of client-side template such as dust.js is the ability to completely unit test the views with mock json fixtures.

So here is a simple thing we do.

1. create a template for an app/page

Dust Template
---------------

    {?tags}
     <ul>{~n}
      {#tags}
        {~s} <li>{.}</li>{~n}
      {/tags}
     </ul>
    {:else}
      No Tags!
    {/tags}
    {^likes}
     No Likes! 
      {:else}
       <ul>{~n}
       {#likes}
         {~s} <li>{.}</li>{~n}
       {/likes}
      </ul>
    {/likes}
2. every template has its associated json file with one more more mock object prefixed with _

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


3. Use BDD /jasmine to write unit tests

4. Integrated the same to our web-app endpoint to read the template and mock json via url params and develop ui modules and pages with mock json and dust templates