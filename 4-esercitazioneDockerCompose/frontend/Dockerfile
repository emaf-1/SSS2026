# Clone e Build Angular stage
FROM node AS build

RUN apt-get update && apt-get install -y git && \
    git clone https://github.com/mmenapace/SomeBankingApp.git /app

WORKDIR /app/frontend

RUN npm i && \
    ./node_modules/.bin/ng build

# Runtime nginx stage
FROM nginx
COPY --from=build /app/frontend/dist/SomeBankingFrontend/browser /usr/share/nginx/html/