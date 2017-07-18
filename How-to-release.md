As the maven release plugin does not yet support bower, the versions in `bower.json` have to be adapted manually.

- remove `-SNAPSHOT` in `/org.eclipse.repository/bower.json`
- remove `-SNAPSHOT` in `/org.eclipse.winery.topologymodeler/bower.json`
- execute `mvn -B release:prepare`
- check that each `pom.xml` contains the updated version number.
- increase version number in /org.eclipse.repository/bower.json and add `-SNAPSHOT`
- increase version number in /org.eclipse.winery.topologymodeler/bower.json and add `-SNAPSHOT`
- execute `mvn release:perform`
