## prerequisites
- Java 11
- Docker 

### Make Java 11 default on Mac
- find which java:
  - ```/usr/libexec/java_home -V```
- edit `~/.bash_profile` `JAVA_HOME` var with the correct path for example:
```export JAVA_HOME=/usr/libexec/java_home -v jdk-11.0.7```

### IntelliJ users
- Make sure lombok plugin is installed 
- Preferences | Build, Execution, Deployment | Compiler | Annotation Processors -> Mark 'Enable annotation processing'

## Run tests
```bash
docker-compose up -d
./gradlew build
```

## Run with UI
```bash
git clone git@github.com:ticktok-io/ticktok-ui.git
cd ticktok-ui
npm install
npm start
```
Access the UI from localhost:3000
