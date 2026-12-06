# Stage 1: Angular Build 
FROM node AS build
WORKDIR /app
COPY . .
RUN npm i
RUN ./node_modules/.bin/ng build

# Stage 2: Runtime Nginx
FROM nginx:alpine
WORKDIR /usr/share/nginx/html
RUN rm -rf ./*
COPY --from=build /app/out .
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
