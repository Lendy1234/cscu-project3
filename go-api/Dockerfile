FROM golang:1.22 AS build
WORKDIR /src

COPY go.mod ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/go-api .

FROM alpine:latest AS final
WORKDIR /app

COPY --from=build /app/go-api .

EXPOSE 9090

ENTRYPOINT ["./go-api"]
