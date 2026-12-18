# Image de base : WordPress officiel
FROM wordpress

# Health Check : verifie toutes les 30 s que WordPress repond
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -fsS -o /dev/null http://localhost/wp-login.php || exit 1

# Port utilise par Apache dans le conteneur
EXPOSE 80
