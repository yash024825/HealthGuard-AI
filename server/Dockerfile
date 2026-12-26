
# 1. Use official Node.js 22 image
FROM node:22-slim

# 2. Set working directory inside container
WORKDIR /app

# 3. Copy dependency files
COPY package*.json ./

# 4. Install production dependencies
RUN npm ci --omit=dev

# 5. Copy backend application source code
COPY . .

# 6. Expose Express port
EXPOSE 5000

# 7. Start Express server
CMD ["npm", "start"]
