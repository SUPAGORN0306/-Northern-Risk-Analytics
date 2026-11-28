FROM node:22-alpine AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable && corepack prepare pnpm@11.25.0 --activate

# Install frontend dependencies
FROM base AS deps
WORKDIR /repo/frontend
COPY frontend/package.json frontend/pnpm-lock.yaml ./
RUN pnpm install --no-frozen-lockfile

# Build Next.js production bundle offline with self hosted fonts
FROM base AS builder
WORKDIR /repo
COPY scripts ./scripts
COPY shared ./shared
COPY frontend ./frontend
COPY --from=deps /repo/frontend/node_modules ./frontend/node_modules

WORKDIR /repo/frontend
ARG NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
ARG NEXT_PUBLIC_SITE_URL=http://localhost:3000
ENV NEXT_PUBLIC_API_BASE_URL=$NEXT_PUBLIC_API_BASE_URL
ENV NEXT_PUBLIC_SITE_URL=$NEXT_PUBLIC_SITE_URL
ENV NEXT_TELEMETRY_DISABLED=1

RUN pnpm run build

# Minimal production runner
FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

COPY --chown=node:node --from=builder /repo/frontend/package.json ./package.json
COPY --chown=node:node --from=builder /repo/frontend/next.config.mjs ./next.config.mjs
COPY --chown=node:node --from=builder /repo/frontend/public ./public
COPY --chown=node:node --from=builder /repo/frontend/.next ./.next
COPY --chown=node:node --from=builder /repo/frontend/node_modules ./node_modules
RUN chown node:node /app

USER node
EXPOSE 3000

CMD ["./node_modules/.bin/next", "start"]
