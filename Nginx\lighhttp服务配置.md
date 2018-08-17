 # Nginx :
 ```
upstream monitor_server {
    server 192.168.0.131:80;
        server 192.168.0.132:80;
}
 
server
{
    listen 80;
    server_name nagios.xxx123.tk;
    location / {
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; 
        proxy_pass http://monitor_server;
    }
    access_log logs/nagios.xxx123.tk_access.log;
}
```
# lighttpd:
```
$HTTP["host"] == "xxx.domain.com" {  
  proxy.server = (""=>  
    (  
      ("host" =>"127.0.0.1","port"=>8080)  
    )  
  )  
}  
```
