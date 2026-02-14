.PHONY: build run stop

build:
	docker build -t myapp .

run:
	docker run -d -p 8080:8080 --name myapp myapp

stop:
	docker stop myapp && docker rm myapp
