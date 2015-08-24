# Shiny Server Resources
- http://www.rstudio.com/products/shiny/download-server/
- http://rstudio.github.io/shiny-server/latest/
- https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-centos-6

---- 

# Useful Commands
#### Access server
<pre><code>
$ ssh do-shiny-1
</code></pre>

#### Starting, restarting, and stopping the shiny server
<pre><code>
$ sudo start shiny-server
$ sudo restart shiny-server
$ sudo stop shiny-server
</code></pre>

#### Check the status of the server
<pre><code>
$ status shiny-server
</code></pre>

#### Edit permissions in the app folder if png or pdf devices are used
<pre><code>
$ sudo chmod 757 -R /srv/shiny-server/heatmapper/
</code></pre>

#### Check the IP Adress for the server
<pre><code>
$ curl -s checkip.dyndns.org | sed -e 's/.*Current IP Address: //' -e 's/<.*$//'  
</code></pre>

---- 

# Important files/locations
#### Config file used to run server 
/etc/init/shiny-server.conf

#### Customizable config file, contains info on directory and port used
/etc/shiny-server/shiny-server.conf

#### Default directory used, specified in config file 
/srv/shiny-server/

#### Default directory for log files
/var/log/shiny-server/

#### IP
http://107.170.146.233/
