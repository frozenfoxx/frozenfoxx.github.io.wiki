# Commands

## Secrets
* __Generate a secret:__ `rails secret`

## Running
* __Run in development mode:__ `rails s`
* __Run on all interfaces:__ `rails s -b 0.0.0.0`
* __Run in production mode:__ `SECRET_KEY_BASE=$(rake secret) rails s -e production`

# Troubleshooting

## Websockets
* __Issue:__ clients cannot complete websocket connections.  Usually get errors in the log of `Request origin not allowed`.
* __Solution:__ either whitelist origins in the relevant environment configuration file or disable forgery protection entirely with: `
config.action_cable.disable_request_forgery_protection = true` in the relevant configuration file.