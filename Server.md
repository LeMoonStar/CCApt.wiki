## CCApt-Server

### Setup your server

First you will need to upload your lua script that you want to get over CCApt to your server!                           
In our case CCApt.lua we upload it in `var/www/html/projects/CCApt/CCApt.lua` for our Apache 2 web server.

Now we need to create the an install-info-file.                     
In our case is is at the same folder as the lua file:`var/www/html/projects/CCApt/CCApt.iif`.            
In this file are all informations for the instalation.
In our file is following text:

***
  
             
`<files> `               
`projects/CCApt/CCApt.lua`            
`<dependendies>`            
`<script>`

***

The install-info-file structure is simple:

`<files>`                   
`[server-path] [destination-path]` -- the lua scripts that will be installed.         
`<dependendies>`         
`[package] [version] [optional server]`        (optional) -- packages that need to be installed for this package.         
`<script>`                             
`install [optional install script]`      (optional) --script that will be run after installation.    
`remove [optional remove script]`        (optional) --script that will be run after removal.

***

CCApt-index-file.
In this file all packages of this server are listed.                
This file needs to be named CCAptindex.txt and needs to be in the home of your webserver.             
In our case `var/www/HTML/CCAptindex.txt`           
CCAptindex.txt:                

***

`CCApt /Projekts/CCApt/CCApt.iif 1.0.1`


***
The structure of the CCApt index file is also simple:            

`[package name] [install info file path] [version]`


***

Done! Your server should run now.