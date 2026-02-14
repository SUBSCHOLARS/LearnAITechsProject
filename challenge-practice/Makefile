.PHONY: build run stop

build:
	docker build -t go-http-server .

run:
	docker run -d -p 8080:8080 --name go-http-server go-http-server

stop:
	docker stop go-http-server && docker rm go-http-server
