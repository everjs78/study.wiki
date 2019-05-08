# tip
* image size 
  *   docker image ls
# multistage
* 이전 stage의 결과만 재사용
    * COPY --from=
~~~
FROM golang:1.7.3 AS build
WORKDIR /go/src/github.com/alexellis/href-counter/
RUN go get -d -v golang.org/x/net/html  
COPY app.go .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o app .

FROM alpine:latest  
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=build /go/src/github.com/alexellis/href-counter/app .
CMD ["./app"]
~~~
# image 사이즈 줄이기
* 되도록 RUN에서 여러 command 실행. 각 run마다 layer가 생성되기 때문 
~~~
RUN apt-get update && apt-get install -y \
    package-one \
    package-two 
 && rm -rf /var/lib/apt/lists/*
~~~
