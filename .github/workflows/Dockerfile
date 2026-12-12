# Stage 1: Build
FROM golang:1.23-alpine AS builder
WORKDIR /app

# Install CA certificates so HTTPS calls work in scratch
RUN apk --no-cache add ca-certificates

COPY go.mod go.sum ./
RUN go mod download
COPY . .

# Compile a static binary with stripped debug symbols (-s -w)
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server .

# Stage 2: Hardened Runtime (0 MB base)
FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app/server /server

# Run as a non-root UID (no /etc/passwd needed in scratch)
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["/server"]
