# Prometheus scrape config

scrape_configs:
  - job_name: 'espurna' \
    metrics_path: '/api/metrics' \
    params: \
      apikey: ['apikeyapikey'] \
    static_configs: 
      - targets: ['espurna-blabla.lan:80']