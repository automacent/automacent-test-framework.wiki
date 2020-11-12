```
mvn -U clean test
	[-Dautomacent.reportdir=<absolute or relative path of report directory>]
        [-Dautomacent.listeners=<fully qualified class name of custom listeners if any>]
	[-Dautomacent.launcherClients=<value>]
	[-Dautomacent.runName=<value>]
	[-Dautomacent.batchNumber=<value>]
	[-Dautomacent.retryMode=<value>]
	[-Dautomacent.recoveryClasses=<value>]
	[-Dautomacent.timeoutInSeconds=<value>]
	[-Dautomacent.slowdownDurationInSeconds=<value>]
	[-Dautomacent.repeatMode=<value>] OFF | INVOCATION_COUNT | TEST_DURATION 
	[-Dautomacent.testDurationInSeconds=<value>]
	[-Dautomacent.invocationCount=<value>]
	[-Dautomacent.delayBetweenIterationInSeconds=<value>]
	[-Dautomacent.ieDriverLocation=<value>]
	[-Dautomacent.chromeDriverLocation=<value>]
	[-Dautomacent.geckoDriverLocation=<value>]
	[-Dautomacent.scriptTimeoutInSeconds=<value>]
	[-Dautomacent.pageLoadTimeoutInSeconds=<value>]
	[-Dautomacent.socketTimeoutInSeconds=<value>]
	[-Dautomacent.screenshotType=<value>]
	[-Dautomacent.screenshotMode=<value>]
	[-Dautomacent.screenshotModeForIteration=<value>]
	[-Dautomacent.browser=<value>]
	[-Dautomacent.baseUrl=<value>]
	[-DdebugMode=<true|false>]
		-Dautomacent.testsuites=<comma separated absolute or relative path of suites>
```