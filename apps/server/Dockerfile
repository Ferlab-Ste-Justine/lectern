ARG NODE_IMAGE=node:24.23.0-alpine

#######################################################
# Builder: install all deps, compile TS to JS, then
# extract a production-only copy of the server package
#######################################################
FROM ${NODE_IMAGE} AS builder

WORKDIR /build

RUN npm i -g pnpm@12

COPY . ./

RUN pnpm install --frozen-lockfile --ignore-scripts
RUN pnpm nx build @overture-stack/lectern-server

# Production node_modules only (no nx, typescript, esbuild, ...).
# The workspace dependency (lectern-dictionary) is packed with its built dist/.
RUN pnpm --filter @overture-stack/lectern-server deploy --prod --legacy --ignore-scripts /prod \
	&& rm -rf /prod/dist \
	&& cp -r apps/server/dist /prod/dist

#######################################################
# Runtime
#######################################################
FROM ${NODE_IMAGE}

ARG COMMIT=""

# Pick up Alpine security fixes not yet in the base image, and remove the
# package managers bundled in the node image: they are not needed at runtime
# and ship their own (often vulnerable) dependencies.
RUN apk upgrade --no-cache \
	&& rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
		/usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
		/usr/local/bin/yarn /usr/local/bin/yarnpkg /opt/yarn-*

# create our own user to run node, don't run node in production as root
ENV APP_USER=lectern
ENV APP_UID=9999
ENV APP_GID=9999
RUN addgroup -S -g $APP_GID $APP_USER \
	&& adduser -S -u $APP_UID -G $APP_USER $APP_USER \
	&& mkdir -p /usr/src/app \
	&& chown ${APP_USER}:${APP_USER} /usr/src/app

WORKDIR /usr/src/app

COPY --from=builder --chown=${APP_USER}:${APP_USER} /prod ./

USER ${APP_USER}:${APP_USER}

EXPOSE 3000

ENV COMMIT_SHA=${COMMIT}
ENV NODE_ENV=production

CMD ["node", "dist/server.js"]
