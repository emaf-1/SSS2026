#build
FROM node AS build

RUN apk add --no-cache git && \
    git clone -b develop https://github.com/mmenapace/SomeBankingApp.git /app

WORKDIR /app/frontend
RUN sed -i "s|http://127.0.0.1:8000|http://localhost/api|g" src/app/core/auth.ts && \
    npm ci && \
    npm run build

#runtime
FROM nginx
COPY --from=build /app/frontend/dist/SomeBankingFrontend/browser /usr/share/nginx/html/
RUN sed -i 's|index  index.html index.htm;|index  index.html index.htm;\n        try_files $uri $uri/ /index.html;|g' /etc/nginx/conf.d/default.conf
