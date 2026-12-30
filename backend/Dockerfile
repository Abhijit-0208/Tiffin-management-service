FROM node:20-alpine AS builder

WORKDIR /app

RUN apk add --no-cache openssl

COPY package.json package-lock.json ./
COPY prisma ./prisma

RUN npm ci
RUN npm run prisma:generate

COPY nest-cli.json tsconfig.json ./
COPY src ./src
COPY libs ./libs

RUN npm run build

FROM node:20-alpine AS runner

WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3001

RUN apk add --no-cache openssl

COPY package.json package-lock.json ./
COPY prisma ./prisma

RUN npm ci --omit=dev
RUN npm run prisma:generate

COPY --from=builder /app/dist ./dist

USER node

EXPOSE 3001

CMD ["node", "dist/src/main"]
