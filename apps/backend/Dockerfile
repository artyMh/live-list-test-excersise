FROM node:24.24-alpine3.25 AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable

COPY . /usr/src/app
WORKDIR /usr/src/app
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --frozen-lockfile
RUN pnpm --filter=@app/core run build
RUN pnpm --filter=@app/backend run build

EXPOSE $PORT
CMD ["node", "apps/backend/dist/index.js"]