Goal
--------

Most often we have mark-up that needs to be re-used across different pages and use cases. Dust already provides constructs to write partials and inherit and extend templates. But wrting reusable, local or globally scoped partials/components, with support for branching logic, default/ fallback values, inline documentation for the expected params is not always easy. We have been exploring a few options here at linkedin on how to use one ore more of these inbuilt constructs effectively to support the common use cases that are shared across different pages/apps at linkedin

How to build reusable partials/ templates.
---

* *Partials with {>partial/} syntax for shared mark-up and default/fallback values in the markup, for param declaration*

* *Inline params for aliasing values and creating default values*

* *Blocks{+block/} and Inline partials with < and + syntax for placeholder or global values*

* *Combination of partials and @ helpers*

* *Combination of Inline partials/blocks (+ and <) and the @ helper*

* *Extending the > syntax to take params as part of the  {> partial a=b /} and @param helpers for defining global values and default values*


Lets us discuss each of the above options:

A simple use case is displaying a degree icon on the linkedin profile based on the connection strength (a.k.a distance). A connection on linkedin can be directly connected

Helpers with @ syntax
------------------------------

1. client rendered, inline to the template, can be rendered on server with js engine
2. anything possible in javascript can be done in a helper tag
3. they are not limited to been lambda's in JSON, hence cacheable on CDN as any other javascript 
4. context modification on the fly to append more info to the given JSON

Partials with {>partial/} syntax
--------------------------

1. best bet for shared/ common snippets of markup, but writing resusable partials is not easy
2. the mark-up is inline and thus supports redability, rather than javascript code generating markup in a @helper
