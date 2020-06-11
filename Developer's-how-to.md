## prerequisites

# Mac developers
- install java 11 follow - https://www.oracle.com/java/technologies/javase-jdk11-downloads.html
- find which java (mac):
  - `/usr/libexec/java_home -V`
- edit `~/.bash_profile` `JAVA_HOME` var with the correct path for example:
`export JAVA_HOME=/usr/libexec/java_home -v jdk-11.0.7`

- lombok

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

