# 1) Node.js base image (version 20)
FROM node:20

# 2) Working directory
WORKDIR /usr/src/app

# 3) Copy the full monorepo (Next needs workspace context too)
COPY ../../.. .

# 4) Enable Corepack and install only web + shared packages
RUN corepack enable && pnpm i --filter "./apps/web" --filter "./packages/*" --filter .

# 5) Move into the web app directory
WORKDIR /usr/src/app/apps/web

# 6) Expose Next.js dev port
EXPOSE 3000

# 7) Start Next.js dev server
CMD ["pnpm","dev"]
