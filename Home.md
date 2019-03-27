ReportNG

## Use Skip Execution mode as Fail Fast
   In your TestListener class and method onTestFailure set system property "org.uncommons.reportng.skip.execution" true : 
    
     public class TestListener extends TestListenerAdapter {
     @Override
     public void onTestFailure(ITestResult iTestResult) {
         System.setProperty("org.uncommons.reportng.skip.execution", "true");
     }
     }

 In this case the skip execution mode is enabled upon first test failure, so the rest of the testNG tests will be skipped upon first failure and not in a specific test.