Welcome to the dustjs wiki!


Dust Templating provides to features to resuse and write DRY markup. Here are some of the concepts that can be used together to create resusable dust widgets/ modules. 


Template Inheritance
----------------------------

Dust by default allows template inheritance with the concept of partials and inline partials

Example 1:
--------------------

*partial.tl  ( this serves as the base template )*

     
       {+greeting} Hola {/greeting}
       {+world} World {/world}


*main_without_override.tl  ( this serves as the child template )*


      {>partial/}

*output*

When the main_without_override.tl is rendered ...

  Hola
  World

main_with_override.tl  ( this serves as the child template )
-----------------

      {>partial/}
       {<greeting}
         Hello
       {/greeting}

*output*


When the main_with_override.tl  is rendered ...

  Hello
  World


*main_with_loops.tl*


      {>partial/}
       {#projects
         {<greeting}
           Hello {.name}
        {/greeting}
        {/projects}
        {<world}{/world} {! override to print nothing !}


*output*


When the main_with_loops.tl  is rendered ... ( says projects has three entries with the name field )

   Hello project 1
   Hello project 2
   Hello project 3
  
Example 2
---------------

*base.tl*

	    {+greeting}hello{/greeting}
	    {+world/}

*footer.tl*

      Common footer

*base_end.tl*


	    {>"footer"/}
	    {+bye} bye {/bye}


*main.tl*

	      {>"head"/}
	        BODY
	      {>"foot"/}

*head.tl*

	     {>"base"/}
	     {<world} World {/world}
	        START

*foot.tl*

	      END
	      {>"base"/}
	      {<greeting}bye{/greeting}

*foot_with_no_end.tl*

	      END
	      {>"base_end"/}
	      {<bye} {! Do not print bye | }{/bye}




*output ( when I render main.tl with foot.tl )*

hello World START  BODY  END bye


*output ( when I render main.tl with foot_with_no_end.tl )*

hello World START  BODY  END common footer


Composable templates?
---------------------

    {^xhr}
      {>base_template/}
    {:else}
      {+main/}
    {/xhr}
    {<title}
      Child Title
    {/title}
    {<main}
      Child Content
    {/main}



Dynamic Partials
----------------

The name of the partial can be determined at render time. Primarily useful when a partial is loaded based on the ab-test key.

{>"/path/{abkey}.tl"/}

Dynamic Partials allow to conditionally chose between oen block or other block of markup based on the context. Since dust is inherently logic less, dynamic partials allow us to write conditional markup that can be reused based on current context.




How to do Global Aliases?




How to Dynamic Partials?