# oven/bun:1.3.14-alpine
FROM oven/bun:1.5.0-alpine@sha256:7e147893b5d516a55e86dddb9e2613c9ff255533f43d88ae870f5fc86e897645
ENV NODE_ENV=production
WORKDIR /app
COPY server.ts .
# Root, because Railway mounts volumes owned by root; a non-root user could not write DB_PATH there.
CMD ["bun", "server.ts"]
