# Caddy tự dựng (D-110): nhị phân phát hành v2.11.7 và image `caddy:2.11.7-alpine` dựng bằng Go 1.26.8 (GO-2026-6612 …) trên Alpine
# chưa vá (zlib, brotli-libs) và thượng nguồn chưa dựng lại. Ở đây biên dịch đúng v2.11.7 với các module chuẩn — `main.go` chép
# nguyên từ caddyserver/caddy@v2.11.7 cmd/caddy (Apache-2.0) — bằng Go 1.26.10, `golang.org/x/net` v0.62.0 (go.mod/go.sum trong thư
# mục này, kiểm bằng `go mod verify`), cùng go-jose/v4 v4.1.6, chi/v5 v5.4.0 và klauspost/compress v1.20.2 (GO-2026-6865) vá các advisory đã công bố, rồi đặt lên Alpine 3.24 đã cập nhật. Cấu hình chạy giống image chính thức (biến XDG, cổng,
# WORKDIR, CMD) nên deploy/compose.yaml không đổi cách dùng. Nâng Caddy: sửa go.mod (`go get github.com/caddyserver/caddy/v2@vX`),
# chép lại main.go của tag đó, `go mod tidy`.
FROM golang:1.27.4-alpine3.24@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download && go mod verify
COPY main.go ./
RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o /out/caddy .

FROM alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf
# `apk upgrade`: lấy bản vá Alpine mới nhất mỗi lần dựng (image-scan quét đúng image vừa dựng). mailcap = /etc/mime.types cho file_server.
RUN apk upgrade --no-cache \
 && apk add --no-cache ca-certificates libcap mailcap \
 && mkdir -p /config/caddy /data/caddy /etc/caddy /usr/share/caddy \
 && chmod 1777 /config/caddy /data/caddy
# Chép + setcap trong MỘT layer (BuildKit bind mount từ stage build): `COPY` rồi `RUN setcap` ghi nhị phân 58 MB thêm lần nữa
# (image 125 MB > ngân sách 80 MB). Nghe 80/443 không cần root đầy đủ (như image chính thức); `caddy version` hỏng là dựng hỏng.
RUN --mount=type=bind,from=build,source=/out/caddy,target=/tmp/caddy \
    install -m 0755 /tmp/caddy /usr/bin/caddy \
 && setcap cap_net_bind_service=+ep /usr/bin/caddy \
 && caddy version
ENV XDG_CONFIG_HOME=/config \
    XDG_DATA_HOME=/data
LABEL org.opencontainers.image.title="hm-caddy" \
      org.opencontainers.image.version="v2.11.7" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/caddyserver/caddy"
EXPOSE 80 443 443/udp 2019
WORKDIR /srv
CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]
