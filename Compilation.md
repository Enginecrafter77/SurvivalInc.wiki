# Building the mod from source

Are you impatient for the next release and tired of waiting? Wait no more. By following this easy tutorial, you can have a bleeding edge version of the mod in no time.

> I know that for many users, this is a pretty straightforward thing to do, but I am getting tired of explaining it over and over again and worrying about > whether I didn't forget some detail, so I will try to summarize it on this page and just send people link to this page. This guide is mainly intended for > Windows users, since I am assuming that 99% of users using linux already know how to use git and gradle, or at least can figure it out pretty easily.

## Step 1: Requirements
You need to have JDK 8 installed to compile the mod. Later versions *might* work, but I haven't tested them myself. You can opt for either [Oracle JDK](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) (requires registration on their site, idk why), or [OpenJDK](https://adoptopenjdk.net). Install it, and then proceed to the next step.

You will also need git, since github doesn't allow downloading the metadata. Go over download it on the [git website](https://git-scm.com/downloads), and install it.

## Step 2: Clone the repository
Open up the command line (on windows, launch the "Git Bash" tool if you installed git). Navigate to a directory where you would like your to put the source code. For example, `cd $HOME/Downloads`. Then, run `git clone https://github.com/Enginecrafter77/SurvivalInc.git`. This will create a directory containing the git repository. Enter it using `cd SurvivalInc`. When inside, your command line should be prefixed with '(master)'.

## Step 2.5 (Optional): Checkout your desired version
If you don't want the latest version but rather a more specific version (either a release or commit), you can use 'git checkout <version>' or 'git checkout <commit-id>'. For example, if you wanted version 1.2.7, use 'git checkout v1.2.7'.

## Step 3: Run gradle
In the command line, run `./gradlew build`. After few minutes, you should see 'BUILD SUCCESSFUL' message. At this point, you can close the command prompt. After that, navigate to the directory where you downloaded the source code. Under 'build/libs', there should be few files. You will need just the one **without** the `-sources` suffix. This is your mod file. You can install it like you would install any minecraft mod; by putting it in your minecraft directory.

After that, you should be pretty much done!