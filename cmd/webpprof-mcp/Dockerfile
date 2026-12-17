# syntax=docker/dockerfile:1

# Container image for the webpprof MCP server, published to ghcr.io and listed
# in the official MCP Registry as io.github.levskiy0/webpprof.
#
# The image installs the published module version from proxy.golang.org, so it
# contains exactly what `go install github.com/levskiy0/webpprof/cmd/webpprof-mcp@vX.Y.Z`
# produces. The server speaks MCP over stdio and reads webpprof over HTTP.
#
# Inside the image the default profiler URL is host.docker.internal, which
# Docker Desktop routes to services bound to 127.0.0.1 on the host. On Docker
# Engine for Linux, run with `--network host --url http://127.0.0.1:6061/debug/webpprof/`
# or install the binary with `go install` instead.
#
#   docker build --build-arg VERSION=0.5.1 -t webpprof-mcp cmd/webpprof-mcp

FROM --platform=$BUILDPLATFORM golang:1.27.5-alpine AS build
ARG TARGETOS
ARG TARGETARCH
ARG VERSION
RUN test -n "$VERSION" || (echo "VERSION build argument is required, for example 0.5.1" >&2 && exit 1)
ENV CGO_ENABLED=0 GOFLAGS=-trimpath
RUN GOOS=$TARGETOS GOARCH=$TARGETARCH GOBIN=/out \
    go install -ldflags "-s -w" github.com/levskiy0/webpprof/cmd/webpprof-mcp@v${VERSION} \
    || (mkdir -p /out && GOOS=$TARGETOS GOARCH=$TARGETARCH go install -ldflags "-s -w" github.com/levskiy0/webpprof/cmd/webpprof-mcp@v${VERSION} \
        && cp "$(go env GOPATH)/bin/${TARGETOS}_${TARGETARCH}/webpprof-mcp" /out/webpprof-mcp)

FROM gcr.io/distroless/static-debian12:nonroot
LABEL io.modelcontextprotocol.server.name="io.github.levskiy0/webpprof"
LABEL org.opencontainers.image.source="https://github.com/levskiy0/webpprof"
LABEL org.opencontainers.image.description="Read-only MCP server that lets AI coding agents inspect requests, SQL, logs and findings captured by webpprof."
LABEL org.opencontainers.image.licenses="MIT"
COPY --from=build /out/webpprof-mcp /usr/local/bin/webpprof-mcp
ENV WEBPPROF_ALLOW_DOCKER_HOST=1 \
    WEBPPROF_URL=http://host.docker.internal:6061/debug/webpprof/
USER nonroot:nonroot
ENTRYPOINT ["/usr/local/bin/webpprof-mcp"]
