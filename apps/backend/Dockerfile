FROM node:24.24-alpine3.25 AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable
COPY . /usr/src/app
WORKDIR /usr/src/app
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --frozen-lockfile
RUN pnpm --filter=@app/backend... run build
RUN pnpm --filter=@app/backend deploy --prod /prod

FROM node:24.24-alpine3.25 AS production

WORKDIR /app
COPY --from=base /prod ./
ENV NODE_ENV=production
EXPOSE $PORT
CMD ["node", "dist/index.js"]