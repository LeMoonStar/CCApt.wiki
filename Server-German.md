# CCApt-Server

## Setup eines eigenen Servers

Zuerst müssen Sie Ihr lua-Skript hochladen, das Sie über CCApt dowmloaden wollen!                           
In unserem Fall CCApt.lua wir laden es in `var/www/html/projects/CCApt/CCApt.lua` für unseren Apache 2 Webserver hoch.

Nun müssen wir die Installations-Info-Datei erstellen.                     
In unserem Fall ist es im selben Ordner wie die lua-Datei:`var/www/html/projects/CCApt/CCApt.iif`.            
In dieser Datei befinden sich alle Informationen für die Installation.
In unserer Datei steht folgender Text:

***
  
             
`<Files> `               
`Projects/CCApt/CCApt.lua`            
`<dependenies>`            
`<script>`

***

Die Struktur der install-info-file ist einfach:

`<files>`                   
`[Server-Pfad] [ziel-pfad]` -- die lua-Skripte, die installiert werden.         
`<dependenies>`         
`[paket] [version] [optionaler server]` (optional) -- Pakete, die für dieses Paket installiert werden müssen.         
`<script>`                             
`install [optionales Installationsskript]` (optional) --Skript, das nach der Installation ausgeführt wird.    
`remove [optionales remove script]` (optional) --Skript, das nach dem Entfernen ausgeführt wird.

***

CCApt-index-Datei.
In dieser Datei werden alle Pakete dieses Servers aufgelistet.                
Diese Datei muss den Namen CCAptindex.txt tragen und sich im Home Verzeichnis Ihres Webservers befinden.             
In unserem Fall `var/wwww/HTML/CCAptindex.txt`.           
CCAptindex.txt:                

***

`CCApt /Projects/CCApt/CCApt.iif 1.0.1`.


***
Auch der Aufbau der CCApt-Indexdatei ist einfach:            

`[Paketname][Pfad der Installations-info-datei][Version]` 


***

Erledigt! Ihr Server sollte jetzt laufen.