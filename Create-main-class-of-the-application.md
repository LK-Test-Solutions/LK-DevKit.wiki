Create a new class with a main method


`import org.opentdk.api.application.BaseApplication`
`public class Application extends BaseApplication {`
	`public static void main(String[] args) throws Exception {`
		`new Application(args);`
	`}`
	`public Application(String[] args) throws Exception {`
		`parseArgs(ERuntimeProperties.class, args);`
		`initRuntimeProperties(ERuntimeProperties.class, EAppSettings.class);`
	`}`
`}`
