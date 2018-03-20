# Deploy

Clone the repo (competec branch)

```
git clone -b competec git@github.com:Competec/ssehub.git
```

Build image

```
cd ssehub
docker build -t sse-hub .
```

Login to docker using `docker login` command returned by executing:
```
aws ecr get-login --no-include-email --region eu-central-1
```

Tag & push the docker image

```
docker tag sse-hub:latest 426189372068.dkr.ecr.eu-central-1.amazonaws.com/sse-hub:latest
docker push 426189372068.dkr.ecr.eu-central-1.amazonaws.com/sse-hub:latest
```
