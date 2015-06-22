
### Style Guide




### Naming Convention

* Class_Type_Or_Package - upper case with underscore <br>
   basically if you access the object via SUAVE.*, it should have this naming style.  The underscores are chosen here to permit the inclusion of acronyms if needed.
* any_variable_name - lower case with underscore <br>
   this includes working variables and instantiated objects.
* field_name - lower case with underscore
* chunk similar field types under a containing field
* bias names towards being specific
* write out field name verbosely, but try to keep short


### Development Life Cycle

As you develop new features for SUAVE, this is generally how you can expect your feature to evolve, in terms of its level of abstraction, and where it lives.

1. Prototype - Workspace <br>
   Either a new function or class.  Test these within your workspace folder. If you are developing a new analysis approach, for example for aerodynamics or weights, **you can usually start with a function**.  If you are working off of an object like a wing, you can abstract the objects as needed.  Generally the lowest level object you'll use is the SUAVE.Core.Data class.  <br>
   A lot of development can be accomplished in a local environment within your workspace folder.

2. Initial Integration <br>
   Once you're comfortable that your new feature works robustly, and that it has been tested, it's time to integrate it into SUAVE.  Here are some tips for identifying where it could live.
   - SUAVE.Methods - if it's a python function.  Ping the [forum](http:suavecode.github.io/forum) if you want to double check your decision!
   - SUAVE.Analyses - if it's an object that manages an analysis like aerodynamics
   - SUAVE.Components - if it's just a data storage container for a vehicle component like a wing or landing gear
   - SUAVE.Attributes - if it's just a data storage container for any other type of object, like atmospheres or water
   At this point you might be initiating a pull request to contribute the code back to the main repository.
  
3. Full-Blown Subpackage <br>
   As you write more code, and follow the SUAVE style of keeping one file per object, you will need to create a folder to contain a subpackage.  This step may come later in the life of your code, so don't rush to it if you don't need the extra overhead.



