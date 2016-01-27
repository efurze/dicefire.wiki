Welcome to the dicefire wiki!

## Things to Generally be Aware of

######To debug the server:

* Open Gruntfile.js and uncomment this line:

         //nodeArgs: ['--debug-brk']
* Stop and restart the server (the automatic grunt restart doesn't work for this)
* Point your browser to 127.0.0.1:1337  [localhost doesn't always work for some reason]
* Wait ~20 seconds. It's pretty slow to connect

######If You Add a New Client-Side File 
add it to

      views/partials/includes.hbs

which is automatically inserted to all the client layouts.

######Keep Client Code Cross-Platform

Unless it's something that you're sure will only run in the browser (like the Uploader or WebWorker), make sure all client code is runnable in node. All that means is adding the following to the bottom of every file:

      if (typeof module !== 'undefined' && module.exports){
	   module.exports = <ModuleName>;
      }

Make sure the _ModuleName_ you export matches the classname that's visible in the browser. And if your file uses any external classes, you'll need to require them inside of a similar wrapper:

      if (typeof module !== 'undefined' && module.exports) {
	   var Globals = require('../globals.js');
      }


######Runtime ASSERTS

There's an ASSERT function available as Globals.ASSERT client-side or Logger.ASSERT server-side (this should probably be merged into a single globally-available function). If something asserts client-side, an ERROR-level log statement is made of the stack-trace (which triggers an error report upload) and the debugger is triggered. Server-side just logs the stack trace. Obviously there's no preprocessor in javascript, so the assert condition check will always run even if asserts are globally disabled.

######Globals.implements

This is kind of silly, but I hate javascript's lack of static typing. As a semi-workaround, I added this function in Globals:

       Globals.implements = function(obj, iface) 

Which returns true iff _obj_ has every function that _iface_ does. I've found this useful in using the half-assed interfaces some of the classes use as listeners/controllers, so you'll see 

      Globals.ASSERT(Globals.implements(this, whatever.interface))

in a lot of the constructors.

-----------
[Client Overview](https://github.com/mikeslemmer/dicefire/wiki/Client-Overview)

[Server Overview](https://github.com/mikeslemmer/dicefire/wiki/Server-Overview)

[Code Layout](https://github.com/mikeslemmer/dicefire/wiki/Code-Layout)

## Thunderdome

## User-Generated AI Submission


# Logging Facilities

## Client

## Server

# Error Reporting
