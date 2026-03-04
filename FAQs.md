# Can I use TLS with Perlite
Yes, there are different ways to do this. One way is to simply add the TLS settings in Nginx config of Perlite. If you use Docker, you can do this in the [perlite.conf](https://github.com/secure-77/Perlite/blob/main/web/config/perlite.conf) You also need to adjust the docker-compose file to mount your certificates into your container. Another way is to setup a reverse proxy to handle the SSL offloading. 
Some resources:
- [TLS in nginx on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04)
- [certificates for nginx in docker](https://faun.pub/setting-up-ssl-certificates-for-nginx-in-docker-environ-e7eec5ebb418)

# Can I password protect Perlite
Yes, but this need to be done by a third party service:
- [Perlite Access Control via Authentik](https://secure77.de/perlite-access-control-via-authentik/)

or your webserver (nginx). for example you can use Basic Authentication or Mutal (Client Certificate) Authentication.
- [http basic authentication](https://docs.nginx.com/nginx/admin-guide/security-controls/configuring-http-basic-authentication/)
- [mutual ssl over nginx](https://medium.com/@joelvivek/mutual-ssl-over-nginx-e45cab2e89e2)

# Can I (password) protect specific files or folders in Perlite
No, at the moment there is no file or folder specific protection implemented in Perlit but you can use authentik with some restrictions [Perlite Document Control via Authentik](https://secure77.de/perlite-access-control-via-authentik/#document-control)

# Can I use plain HTML in Perlite
Yes, If you want to use raw html you can set the following environment variable to false [HTML_SAFE_MODE](https://github.com/secure-77/Perlite/wiki/03---Perlite-Settings#html_safe_mode)

# Why is only perlite and not also perlite_web on docker hub
Because perlite_web is just a default Nginx image that is created when you run docker-compose for the first time. The reason why this is not maintained on docker-hub: this way you can always use the latest official Nginx image without having to wait for a new Perlite image from my side.

# Are Obsidian extensions supported
No, custom extensions or plugins like Excalidraw are not supported.

# Image captions (alt text) and size
You can use the following syntax to provide both, image alt text and size attributes for your embedded images. See Issue #92

Image with size and description

`![[docs/Pasted image 202401101247081.png|Description of the image contents|100x100]]`

will render as
```html
<img class="images" width="100" height="100" alt="Description of the image content|" src="Demo/Demo Documents/docs/Pasted image 202401101247081.png">
```
Image with description only

`![[docs/Pasted image 202401101247081.png|Description of the image content]]`

will render as
```html
<img class="images" alt="Description of the image contents" src="Demo/Demo Documents/docs/Pasted image 202401101247081.png">
```
Image with size only

`![[docs/Pasted image 202401101247081.png|100x100]]`

will render as
```html
<img class="images" width="100" height="100" alt="image not found" src="Demo/Demo Documents/docs/Pasted image 202401101247081.png">
```

