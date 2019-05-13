## How to build server docker
```bash
$ cd dashboard
$ npm install 
$ npm run build
$ cd ..
$ docker-compose up -d
$ ./gradlew build
$ docker build -t app .
```

