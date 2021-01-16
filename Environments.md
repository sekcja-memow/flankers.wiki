This section explains how application behaves based on specified environment configuration values. If there is no explanation to a key, it means that it behaves as in laravel documentation, please see it for further instructions if that is the case.

```env
APP_NAME=Laravel
APP_ENV=local
APP_KEY=

# Besides normal debug features such as error logging, enabling this will also add three routes
# to the application - laravel horizon dashboard, /stripe route for stripe client testing,
# and welcome route on the home page api which shows login token for the first user in database,
# this is useful for some edge debugging cases without using http clients to sign user in.
APP_DEBUG=true 

APP_URL=http://localhost
LOG_CHANNEL=stack
LOG_LEVEL=debug

# App is designed to use PostgreSQL and sqlite databases
# out of the box, other systems are not tested.
DB_CONNECTION=sqlite
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=api
# DB_USERNAME=root
# DB_PASSWORD=

BROADCAST_DRIVER=log # or pusher to use websockets
CACHE_DRIVER=file
QUEUE_CONNECTION=sync # or database to use workers
SESSION_DRIVER=file
SESSION_LIFETIME=120

# Redis is not used across the project, but it could
# if deployment solution nees it. Other values
# need to be changed then, for example if you want
# to store sessions in memory store, you will have
# to change session drivers above.
# REDIS_HOST=127.0.0.1
# REDIS_PASSWORD=null
# REDIS_PORT=6379

# Mail configuration, when you send email through the api
# all mails will be send using this gateway.
MAIL_MAILER=
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=null
MAIL_FROM_NAME="${APP_NAME}"

# All user files are stored using s3 compatible 
# backend. This credentials are used for its configuration
AWS_ENDPOINT=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=
AWS_BUCKET=

# Websockets are using laravel-websocket package, which implements
# API by default. Configuration is stored here, altough it is
# used mostly for client side apps.
PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=

# If you need to build the javascript portion of the app (js is used only
# in development environments, build tool will infer websocket client
# keys from here).
MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

```