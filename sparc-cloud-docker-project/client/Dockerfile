# STAGE 1: Base Environment & Layer Caching
FROM node:20-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

# STAGE 2: Development Environment
FROM base AS development
ENV NODE_ENV=development
EXPOSE 3000
CMD ["npm", "run", "dev"]

# STAGE 3: Production Build Generation
FROM base AS builder
RUN npm run build

# STAGE 4: Final Lean Production Server
FROM nginx:alpine AS final
COPY --from=builder /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]