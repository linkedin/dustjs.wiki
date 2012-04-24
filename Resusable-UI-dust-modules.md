Goal
--------

Most often we have mark-up that needs to be re-used across different pages and use cases.

How to build reusable partials/ templates.
---

* *Partials with {>partial/} syntax*

* *Inline params for aliasing values and creating default values*

* *Blocks{+block/} and Inline partials <partial  for default values and global values*

* *@ helpers with @partial syntax that can take a aliases or default params*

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
