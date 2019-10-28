Validate the RunTime settings in PC<br>
Validate the proxy settings<br>
Validate the Run Logic<br>
Validate the Iteration Pacing and think time<br>
Validate the winInet/Socket replay<br>
Validate the authentication settings<br>
Validate the Browser settings<br>
Validate the Cache settings<br>
<br><br>
Validate the HTTPs certificates are properly installed and not expired<br>
Validate the Parameter file and other parameters<br>
Perform the scenario manually to make sure the functionality is working fine<br>
Check whether the web_set_user() function is present at the top of your script<br>
<br><br>
In few instances, we use test credentials in the script, if those credentials expired or not authorized, script will fail in controller<br>
Validate whether the user credentials added to the application user group or distribution list<br>
Some application will have additional layer of security where the user credentials must be added to security group. distribution list or database<br>
Validate whether the application uses third party or in-house authentication/authorization layer<br>
Check whether the actual user credentials has access to the application under test(AUT)<br>
<br><br>
Validate all the instances of your web/app/db servers are up or not.  Also check load balancer and anyother third party servers are up or not<br>
check all the web_reg_find and other checkpoints have been updated.  You can leverage web global function as well.<br>
Have you checked-in the updated script in performance center?<br>
check whether you are running the actual script/scenario in right project/domain.<br>
validate whether all the correlations have been handled in the script<br>
Disable the logging during the load test.  Due to heavy logging controller might go out of memory during testing<br>
Check LoadRunner Controller/LoadGenerator is operations or not<br>
Make sure that your application is not being used by other team.  Block your testing window ahead of your testing<br>
Make sure that you are not running the tests during maintenance window<br>
Make sure that you are using different machines for LG & Controller<br>
<br><br>