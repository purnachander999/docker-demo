docker build -t my-python-app .
docker images
docker run -p 4000:80 <image name/id> -p port localhost:dockerport