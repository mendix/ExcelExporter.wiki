# To update maven library
1. Create a maven project in Intellij
2. Refresh your maven index from `Settings/Preferences | Build, Execution, Deployment | Build Tools | Maven | Repositories`. NOTE: this will take a while but it can be run in the background.
3. Copy the content of the pom.xml in excel exporter to your new project
3. In the pom.xml add/update your dependency (shortcut `Alt + Insert`)
4. Re-imports your maven dependencies

# To update userlib
1. You need to have maven installed and added to your path (https://maven.apache.org/guides/getting-started/windows-prerequisites.html)
2. From the command line, run `mvn dependency:copy-dependencies -DoutputDirectory=OUTPUT_DIR`
3. Copy the newly generated libraries (in OUTPUT_DIR) to your userlib, and possibly remove the old one. Also, make sure the companion files are updated.

Source: https://www.jetbrains.com/help/idea/work-with-maven-dependencies.html#
