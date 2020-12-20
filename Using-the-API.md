# Using the API

**DISCLAIMER**: This guide applies only on versions following commit [5385d38](https://github.com/Enginecrafter77/SurvivalInc/commit/5385d384756639f2ee4fad7304cdc2938acb07e0). If you want to use an older version, you will need to create the source and binary jar manually (using build and sourceJar gradle tasks). Alternatively, you can patch the build.gradle yourself to include the maven publish task, and then use the provided guide.

Since I don't have money for external hosting of maven repository, the process is a little bit more difficult.
The process takes advantage of maven local repositories. That means that in order to use survival inc
as a dependency, you must compile it yourself and publish it to your local repository.

In order to be able to use this guide, you will need git installed.
If you are on Windows system, it is assumed you run all these commands
from inside the "Git Bash" console.

## Creating the maven package
### Get the source code
In order to compile Survival Inc. you need the source code. Head over to the releases page, click on the release you would like to use, and download the source code as zip or tar.gz. If you prefer using git, you can just clone the repository, and checkout to your desired version.
```
git clone http://github.com/Enginecrafter77/SurvivalInc.git
git checkout <version-tag>
```
### Prepare the environment for compilation
This step setups the environment for decompilation of minecraft. It may be also possible to use the setupCiWorkspace task, although I have not tried it yet.
```
./gradlew setupDecompWorkspace
```

### Publish the package to local repository
This step takes care of compiling the mod, and setting up your local maven repository (_~/.m2/repositories/..._)
```
./gradlew pubishToMavenLocal
```

## Adding Survival Inc. to your build.gradle
After you have created the package and added it to
the local maven repository, you need to add it to
your build.gradle file. You are probably already
familiar with this step.

Repositories:
```
repositories {
    mavenLocal()
}
```

Dependency:
```
dependencies {
    deobfCompile 'enginecrafter77.survivalinc:survivalinc_1.12.2:<version>'
}
```

You can find out the version by running `./gradlew printVersion` in the source tree of Survival Inc. (assuming you have just built the package)

Now, to actually add the dependency to the project, you have to rerun the _eclipse_ or _idea_ task.
```
./gradlew <eclipse OR idea>
```