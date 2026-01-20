# ===========================
# Stage 1: Build using .NET SDK
# ===========================
FROM mcr.microsoft.com/dotnet/sdk:9.0-noble AS builder
ARG TARGETARCH
WORKDIR /app

# ---------------------------
# Install ICU for globalization in builder
# ---------------------------
RUN apt-get update && apt-get install -y libicu-dev && rm -rf /var/lib/apt/lists/*

# ---------------------------
# Copy project and restore dependencies
# ---------------------------
COPY cartservice.csproj .
RUN dotnet restore cartservice.csproj -a $TARGETARCH

# ---------------------------
# Copy all source files and publish self-contained single file
# ---------------------------
COPY . .
RUN dotnet publish cartservice.csproj \
    -c Release \
    -p:PublishSingleFile=true \
    -p:PublishTrimmed=true \
    -p:TrimMode=full \
    --self-contained true \
    -a $TARGETARCH \
    -o /cartservice

# ===========================
# Stage 2: Runtime
# ===========================
FROM mcr.microsoft.com/dotnet/runtime:9.0-noble AS final

WORKDIR /app

# Copy self-contained published files from builder
COPY --from=builder /cartservice .

# Expose port and set environment
EXPOSE 7070
ENV DOTNET_EnableDiagnostics=0 \
    ASPNETCORE_HTTP_PORTS=7070

# Run as non-root user
USER 1000

# Start the self-contained executable
ENTRYPOINT ["/app/cartservice"]
