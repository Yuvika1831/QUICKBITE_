FROM node:18

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy entire backend AFTER node_modules
COPY . .

# Install wait-port
RUN npm install -g wait-port

EXPOSE 5000

# Start: wait DB → generate → migrate → seed → start server
CMD sh -c "\
    wait-port postgres:5432 && \
    npx prisma generate && \
    npx prisma migrate deploy && \
    node prisma/seed.js || true && \
    npm start \
"
