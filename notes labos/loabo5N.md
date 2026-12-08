
 openssl s_client -connect web:443
CONNECTED(00000003)
	ça marche
	
80ABF5A1157F0000:error:0A00042E:SSL routines:ssl3_read_bytes:tlsv1 alert protocol version:../ssl/record/rec_layer_s3.c:1593:SSL alert number 70
mauvaise version : tlsv1

---
no peer certificate available

No client certificate CA names sent
	il manque qqchose

Problèmes de compatibilité des certificats : certains certificats ou suites de chiffrement peuvent n’être valides ou compatibles qu’avec certaines versions TLS.

---
SSL handshake has read 7 bytes and written 188 bytes
Verification: OK
	ok

___
	SSL-Session:
    Protocol  : TLSv1.2
    Cipher    : 0000
    Cipher = chiffrement

protocol TLSv1.2 (protocol de chiffrement) TLS (Transport Layer Security)

___

	root@web:/# cd /etc/nginx
	root@web:/etc/nginx# ls
	certs   fastcgi.conf    koi-utf  mime.types         modules-enabled  proxy_params  sites-available  snippets      win-utf
	conf.d  fastcgi_params  koi-win  modules-available  nginx.conf       scgi_params   sites-enabled    uwsgi_params
	root@web:/etc/nginx# cd /etc/nginx/sites-enabled
	root@web:/etc/nginx/sites-enabled# ls
	default
	root@web:/etc/nginx/sites-enabled# cd /etc/nginx/sites-enabled/default
	bash: cd: /etc/nginx/sites-enabled/default: Not a directory
	root@web:/etc/nginx/sites-enabled# cat /etc/nginx/sites-enabled/default

___

## listen 443
[Comment configurer Nginx pour utiliser TLS 1.2 / 1.3 uniquement - nixCraft](https://www.cyberciti.biz/faq/configure-nginx-to-use-only-tls-1-2-and-1-3/#Configure_TLS_1.3_in_Nginx)

Voici un exemple de configuration pour TLS 1.3 uniquement :

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server www.cyberciti.biz;
 
    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SharedNixCraftSSL:10m; 
    ssl_session_tickets off;
 
    # TLS 1.3 only
    ssl_protocols TLSv1.3;
    ssl_prefer_server_ciphers off;
 
    # HSTS (ngx_http_headers_module is required) (63072000 seconds)
    add_header Strict-Transport-Security "max-age=63072000" always;
 
    # OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
 
    # verify chain of trust of OCSP response using Root CA and Intermediate certs
    ssl_trusted_certificate /etc/nginx/ssl/fullchain.pem;
 
    # replace with the IP address of your resolver
    resolver 8.8.8.8;
}


nano /etc/nginx/sites-enabled/default
"# " davant :

 listen 443 ssl default_server;
        listen [::]:443 ssl default_server;

redemarer les services : nginx -s reload

cat /etc/nginx/sites-enabled/default

 listen 443 ssl default_server;
        listen [::]:443 ssl default_server;
___

nano /etc/nginx/sites-enabled/default

	root@web:/etc/nginx# ls
	certs   fastcgi.conf    koi-utf  mime.types         modules-enabled  proxy_params  sites-available  snippets      win-utf
	conf.d  fastcgi_params  koi-win  modules-available  nginx.conf       scgi_params   sites-enabled    uwsgi_params
	root@web:/etc/nginx# cd /etc/nginx/certs
	root@web:/etc/nginx/certs# ls
	web.crt  web.key
	root@web:/etc/nginx/certs#

ssl_certificate   : /etc/nginx/certs/web.crt

ssl_certificate_key : /etc/nginx/certs/web.key

server {
    listen              443 ssl;
    server_name         www.example.com;
    ssl_certificate     www.example.com.chained.crt;
    ssl_certificate_key www.example.com.key;
    ...
}
[Configuration des serveurs HTTPS](https://nginx.org/en/docs/http/configuring_https_servers.html)

___
 ssl_protocols 	TLSv1.3;
___
	ssl_certificate     /etc/nginx/certs/web.crt;
    ssl_certificate_key /etc/nginx/certs/web.key;
    ssl_protocols 	TLSv1.3;
___
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        listen 443 ssl default_server;
        listen [::]:443 ssl default_server;
        ssl_certificate     /etc/nginx/certs/web.crt;
        ssl_certificate_key /etc/nginx/certs/web.key;
        ssl_protocols   TLSv1.3;
___
nginx -s reload
___
openssl s_client -connect web:443 -tls1_3
___
- root@client:/# openssl s_client -connect web:443 -tls1_3
CONNECTED(00000003)




 - `openssl s_client -connect web:443` TLSv1.2 = problème de version

- besoin de le changer en TLSv1.3

- fichier `/etc/nginx/sites-enabled/default`

- mis `ssl_protocols TLSv1.3` 

- recharger nginx : `nginx -s reload`

- commande `openssl` du début + -tls1_3  pour voir si ça fonctionne 