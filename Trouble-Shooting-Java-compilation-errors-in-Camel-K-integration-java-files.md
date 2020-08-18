* Check that there is no _.project_ or _.classpath_ files
* Check logs:
  * View -> Output -> Language Support for Apache Camel
  * View -> Output -> Language Support for Java
* Ensure latest versions of extensions for _Tooling for Camel K_ and _Language Support for Java_ are available
* Check that there is a folder with several Camel jars in _~/.config/Code/User/globalStorage/redhat.vscode-camelk/java-dependencies-3.x.x_
* Check that when opening a Camel java file, the file _.vscode/settings.json_ is updated and contains something like:
```
{
	"java.project.referencedLibraries": [
		"lib/**/*.jar",
		"/home/apupier/.config/Code/User/globalStorage/redhat.vscode-camelk/java-dependencies-3.3.0/*.jar"
	]
}
```
