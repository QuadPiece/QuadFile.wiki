QuadFile has a couple of configuration variables that you can mess with in `conf.py` - Here's an explanation of how they all work.

# HOST

`config["HOST"]` = `String`

Exactly what it sounds like - this is the host that Flask will be listening for requests on

# PORT

`config["PORT"]` = `Int`

Same as above. The port Flask will be listening on.

# DOMAIN

`config["DOMAIN"]` = `String`

This is the string that's used to generate file URLs, just in case your host and domain are different. Which is usually the case when QuadFile is behind a reverse proxy such as nginx, Varnish or Squid

# EXTENDED_DEBUG

`config["EXTENDED_DEBUG"]` = `True/False`

Not yet used, however as the name implies this will be used to determine wether we should output extra debug messages. Not to be confused with `DEBUG` which is used to set Flask's debug setting-

# KEY

`config["KEY"]` = `String`

This is a really basic authentication method. If the key is set to anything but blank, file uploads will have to include the header "X-Hyozan-Auth" (Leftover legacy name) with a value that's identical to the key. This feature is not secure at all, and it's only there for people who want a basic host for themselves where everyone else cannot upload files.

If the key is left blank, no authentication will be performed.

# UPLOAD_FOLDER

`config["UPLOAD_FOLDER"]` = `String`

Simple enough, this is the folder where files will be stored after they're uploaded.

# ALLOW_ALL_FILES

`config["ALLOW_ALL_FILES` = `True/False`