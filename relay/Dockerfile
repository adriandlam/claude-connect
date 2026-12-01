# oven/bun:1.3.14-alpine
FROM oven/bun:1.4.5-alpine@sha256:da816670775f4c2b4e990b6b1847cf5540dcdc721a42033dd331ce7a88ba6a3b
ENV NODE_ENV=production
WORKDIR /app
COPY server.ts .
# Root, because Railway mounts volumes owned by root; a non-root user could not write DB_PATH there.
CMD ["bun", "server.ts"]
