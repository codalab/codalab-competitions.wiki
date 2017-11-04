
Place your certs in the `certs/` folder and specify them in your `.env`, i.e. if you put a cert named `localhost` into your `certs` folder you'd change `.env` to:

```bash
SSL_CERTIFICATE=/app/certs/localhost.crt
SSL_CERTIFICATE_KEY=/app/certs/localhost.key
```

Change your RabbitMQ ports to the SSL versions which are `5671` and `15671`:
```bash
BROKER_URL=pyamqp://rabbit_username:rabbit_password@rabbit:5671//
BROKER_USE_SSL=True
RABBITMQ_PORT=5671
RABBITMQ_MANAGEMENT_PORT=15671
```

Make sure you have ports `80` and `443` open on the machine.
