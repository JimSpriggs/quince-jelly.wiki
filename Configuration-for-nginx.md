/etc/nginx/sites-enabled/village-greens-coop.co.uk

    server {
	client_max_body_size 40M;
	listen 80;
	listen [::]:80 ipv6only=on;

	server_name prestwich-village-greens.uk www.prestwich-village-greens.uk members.village-greens-coop.co.uk;

	location /.well-known/acme-challenge/ {
	    root /var/www/members.village-greens-coop.co.uk;
        }

        location / {
            proxy_pass				http://localhost:8080/;
	    proxy_set_header Host			$host;
	    proxy_set_header X-Real-IP		$remote_addr;
            proxy_set_header X-Forwarded-For	$proxy_add_x_forwarded_for;

	    return 301 https://members.village-greens-coop.co.uk$request_uri;
        }
    }
