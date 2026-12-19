# Week 6 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `ServiceCalc` to **AWS Elastic Beanstalk (.NET 8 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Ishan Paudel
- **Student ID:** c7576136
- **AWS Region:** `ap-southeast-2`
- **Elastic Beanstalk URL:** http://ccd-week6-servicecalc-env.eba-ndqvf9gw.ap-southeast-2.elasticbeanstalk.com
- **WSDL Endpoint Tested:** http://ccd-week6-servicecalc-env.eba-ndqvf9gw.ap-southeast-2.elasticbeanstalk.com/Service1.svc?wsdl
- **Cleanup Confirmed (EB Environment Terminated):** Yes. The AWS console showed `ccd-week6-servicecalc-env` as terminated, and deletion of the lab application was initiated.

## Reflection & Observations
1. `wwwroot/default.html` is served at `/` and returned HTTP 200 in the local smoke test. If an Elastic Beanstalk environment uses a load balancer with `/` as its health-check path, that response lets the load balancer check that the service is responding. The lab's single-instance preset has no load balancer.
2. The live AWS landing page and WSDL both returned HTTP 200. The WSDL exposed six operations. `ClientCalc` called the live SOAP endpoint with inputs `9` and `2` and returned:

   ```text
   Add(9, 2)      = 11
   Subtract(9, 2) = 7
   Multiply(9, 2) = 18
   Divide(9, 2)   = 4.5
   Power(9, 2)    = 81
   SquareRoot(9)  = 3
   ```
3. .NET 8 with CoreWCF runs this SOAP service on ASP.NET Core. The service builds and runs on macOS with the .NET CLI, and the published app can run on Linux. .NET Framework 4.8 uses the Windows-only framework and the original WCF server stack.
4. The starter dependencies triggered NuGet security warnings. The CoreWCF and WCF client packages and affected transitive dependencies were updated. All six tests passed and the final NuGet audit reported no vulnerable packages. `servicecalc-eb.zip` passed its archive integrity check and contains `Procfile`, `ServiceCalc.dll`, and `wwwroot/default.html` at the expected paths. The Elastic Beanstalk environment initially used .NET 11. It was updated to .NET 8 on Amazon Linux 2023, reported health OK, and successfully served all six SOAP operations.
5. Terminating a temporary environment shuts down its running resources, such as the EC2 instance, so they do not continue incurring charges after the lab.

## Local verification

The published service returned HTTP 200 for the landing page and exposed all six SOAP operations in its WSDL. The console client returned the following results for inputs `9` and `2`:

```text
Add(9, 2) = 11
Subtract(9, 2) = 7
Multiply(9, 2) = 18
Divide(9, 2) = 4.5
Power(9, 2) = 81
SquareRoot(9) = 3
```
