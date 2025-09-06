# 1) Use official Node.js image (version 20)
FROM node:20

# 2) Set working directory inside the container
WORKDIR /usr/src/app

# 3) Copy the entire repo into the container
#    (needed so pnpm can see workspace structure)
COPY ../../.. .

# 4) Enable Corepack (bundled with Node) and install deps
#    --filter ensures we install only the API app + shared packages
RUN corepack enable && pnpm i --filter "./apps/api" --filter "./packages/*" --filter .

# 5) Move into the API app directory
WORKDIR /usr/src/app/apps/api

# 6) Expose the dev port (Express runs on 4000)
EXPOSE 4000

# 7) Start the API in dev mode (ts-node-dev)
CMD ["pnpm","dev"]
