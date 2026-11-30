aws ecr get-login-password --region eu-central-2 | docker login --username AWS --password-stdin 885422475595.dkr.ecr.eu-central-2.amazonaws.com



docker tag ads-platform-web:latest 885422475595.dkr.ecr.eu-central-2.amazonaws.com/ads-platform:latest

docker push 885422475595.dkr.ecr.eu-central-2.amazonaws.com/ads-platform:latest
