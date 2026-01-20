# =========================
# Stage 1: Build the Go binary
# =========================
FROM golang:1.23-alpine AS builder

WORKDIR /app

# Install required packages
RUN apk add --no-cache git ca-certificates tzdata

# Copy go.mod and go.sum for dependency caching
COPY go.mod go.sum ./
RUN go mod download

# Copy the rest of the frontend source code
COPY . .

# Build the Go binary
RUN CGO_ENABLED=0 GOOS=linux go build -o frontend .

# =========================
# Stage 2: Minimal runtime image
# =========================
FROM alpine:3.20

# Install runtime dependencies
RUN apk add --no-cache ca-certificates tzdata

WORKDIR /app

# Copy the binary and required asset folders
COPY --from=builder /app/frontend .
COPY --from=builder /app/templates ./templates
COPY --from=builder /app/static ./static

EXPOSE 8080

CMD ["./frontend"]
