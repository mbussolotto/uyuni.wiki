# Eslint for javascript code

# How to run it manually:

```console
cd spacewalk/java
ant -f manager-build.xml jscheckstyle 
```
## Where is the Configuration:

1. the task is executed by ant, is defined by gulp.js look at
```spacewalk/web/html/src/gulpfle.js```

2. the rules are in .eslintrc file ```spacewalk/.eslintrc```

### WIP In future this will run automatically on prs
