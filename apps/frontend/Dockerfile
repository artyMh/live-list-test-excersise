FROM node:24.24-alpine3.25 AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable

FROM base AS build
COPY . /usr/src/app
WORKDIR /usr/src/app
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --frozen-lockfile
RUN pnpm --filter=@app/core run build
RUN pnpm --filter=@app/frontend run build

FROM nginx:stable-alpine AS production
COPY --from=build /usr/src/app/apps/frontend/nginx/default.conf /etc/nginx/conf.d
COPY --from=build /usr/src/app/apps/frontend/dist /usr/share/nginx/html
EXPOSE 80

ENTRYPOINT ["nginx", "-g", "daemon off;"]