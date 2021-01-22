# Using the API

~~**DISCLAIMER**: This guide applies only on versions following commit [5385d38](https://github.com/Enginecrafter77/SurvivalInc/commit/5385d384756639f2ee4fad7304cdc2938acb07e0). If you want to use an older version, you will need to create the source and binary jar manually (using build and sourceJar gradle tasks). Alternatively, you can patch the build.gradle yourself to include the maven publish task, and then use the provided guide. Since I don't have money for external hosting of maven repository, the process is a little bit more difficult. The process takes advantage of maven local repositories. That means that in order to use survival inc as a dependency, you must compile it yourself and publish it to your local repository. In order to be able to use this guide, you will need git installed. If you are on Windows system, it is assumed you run all these commands from inside the "Git Bash" console. In order to compile Survival Inc. you need the source code. Head over to the releases page, click on the release you would like to use, and download the source code as zip or tar.gz. If you prefer using git, you can just clone the repository, and checkout to your desired version. Prepare the environment for compilation using setupDecompWorkspace. It may be also possible to use the setupCiWorkspace task, although I have not tried it yet. Then, you need to setup your local maven repository, and publish Survival Inc to it. After you have created the package and added it to the local maven repository, you need to add it to your build.gradle file. You are probably already familiar with this step.~~

**ATTENTION!** This setup method was deprecated as of 14.01.2021

Since 14.01.2021, Survival Inc. uses [bintray](https://bintray.com/enginecrafter77/mods/survivalinc) to host it's artifacts, so that they may be accessible directly by gradle.

Use this code to add Survival Inc. as a dependency to your project.

```
repositories {
    maven {
        name = 'Enginecrafter77 Maven'
        url = 'https://dl.bintray.com/enginecrafter77/mods'
    }
}

dependencies {
    deobfCompile 'enginecrafter77.survivalinc:survivalinc_1.12.2:<version>'
}
```

The version numbers should normally match with the ones released here on github and on curseforge. If in doubt, check [this](https://bintray.com/enginecrafter77/mods/survivalinc) page under the versions column.