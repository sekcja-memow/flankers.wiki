# Installed support packages 

## Laravel telescope
You need to have local environment enabled by default. This is the case when you copy .env.example anyway. To see monitoring dashboard, navigate to the `/telescope` route.

## Laravel scribe
To generate docs locally, run `php artisan scribe:generate` and navigate to `/docs` route to see documentation.

## Logs
All queue, websocket and app logs are stored in files located inside the ``storage`` directory.