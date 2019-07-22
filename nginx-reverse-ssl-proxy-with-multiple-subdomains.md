Welcome to the How-to-nginx wiki!

1. Update nginx.conf file to add subdomain config.
/etc/nginx/nginx.conf
...
include /etc/nginx/subdomain.conf;
...


2. Create subdomain.conf file 
/etc/nginx/subdomain.conf
stream {
        upstream abc_servers {
                server ip_address_abc_1:443;
                server ip_address_abc_2:443;
        }
        upstream def_servers {
                server ip_address_def_1:443;
                server ip_address_def_2:443;
        }

    map $ssl_preread_server_name  $backend_svr {
     abc.xyz.com abc_servers;
     def.xyz.com def_servers;
    }

    log_format basic '[$time_local] $ssl_preread_server_name $remote_addr $upstream_addr '
                 '$protocol $status $session_time $upstream_connect_time '
                 '$bytes_sent $bytes_received '
                 '$upstream_bytes_sent $upstream_bytes_received ';

    access_log /var/log/nginx/access.log basic;
    error_log  /var/log/nginx/error.log;

    server {
        listen 443;
        proxy_pass $backend_svr;
        proxy_next_upstream on;
        ssl_preread on;
    }
}
