This micro-service accept three environment variables:

1. PCS_UICONFIG_WEBSERVICE_PORT
The public TCP port. Example value: 8003

2. PCS_STORAGEADAPTER_WEBSERVICE_URL
The service URL of underlying micro-service (Storage Adapter). Example value: http://127.0.0.1:8002/v1

3. PCS_UICONFIG_CORS_WHITELIST (optional)
The CORS whitelist. Example value: { 'origins': ['*'], 'methods': ['*'], 'headers': ['*'] }