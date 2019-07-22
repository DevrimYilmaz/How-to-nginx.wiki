# nginx reverse ssl proxy with multiple subdomains<br/>
<br/>
## 1. Update nginx.conf file to add subdomain config.<br/>
/etc/nginx/nginx.conf<br/>
...<br/>
include /etc/nginx/subdomain.conf;<br/>
...<br/>
<br/>
<br/>
## 2. Create subdomain.conf file <br/>
/etc/nginx/subdomain.conf<br/>
stream {<br/>
        upstream abc_servers {<br/>
                server ip_address_abc_1:443;<br/>
                server ip_address_abc_2:443;<br/>
        }<br/>
        upstream def_servers {<br/>
                server ip_address_def_1:443;<br/>
                server ip_address_def_2:443;<br/>
        }<br/>
<br/>
    map $ssl_preread_server_name  $backend_svr {<br/>
     abc.xyz.com abc_servers;<br/>
     def.xyz.com def_servers;<br/>
    }
<br/>
    log_format basic '[$time_local] $ssl_preread_server_name $remote_addr $upstream_addr '<br/>
                 '$protocol $status $session_time $upstream_connect_time '<br/>
                 '$bytes_sent $bytes_received '<br/>
                 '$upstream_bytes_sent $upstream_bytes_received ';<br/>
<br/>
    access_log /var/log/nginx/access.log basic;<br/>
    error_log  /var/log/nginx/error.log;<br/>
<br/>
    server {<br/>
        listen 443;<br/>
        proxy_pass $backend_svr;<br/>
        proxy_next_upstream on;<br/>
        ssl_preread on;<br/>
    }<br/>
}<br/>
