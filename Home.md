ReportNG

## Use Skip Execution mode as Fail Fast
   In your TestListener class upon TestFailure set system property "org.uncommons.reportng.skip.execution" true , like : 
    
     public class TestListener extends TestListenerAdapter {

     @Override
     public void onTestFailure(ITestResult iTestResult) {
         System.setProperty("org.uncommons.reportng.skip.execution", "true");
     }
     }


 In this case the skip execution mode is enabled upon first failure, so the rest of the testNG tests will be skipped.