Welcome to the dicefire wiki!

## Things to Generally be Aware of

######To debug the server:

* Open Gruntfile.js and uncomment this line:

         //nodeArgs: ['--debug-brk']
* Stop and restart the server (the automatic grunt restart doesn't work for this)
* Point your browser to localhost:1337
* Wait ~20 seconds. It's pretty slow to connect

######If you add a new client file 
add it to

      views/partials/includes.hbs

which is automatically inserted to all the client layouts.

######Keep Client Code Cross-Platform

Unless it's something that you're sure will only run in the browser (like the Uploader or WebWorker), make sure all client code is runnable in node. All that means is adding the following to the bottom of every file:

      if (typeof module !== 'undefined' && module.exports){
	   module.exports = <ModuleName>;
      }

Make sure the _ModuleName_ you export matches the classname that's visible in the browser. And if your file uses any external classes, you'll need to require them inside of a similar wrapper.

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
