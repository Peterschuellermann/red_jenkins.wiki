### Proof of concept
We created a proof of concept using 'jenkins_api_client' to interact with jenkins. It returns us the testresults of the latest build, parses these information and saves them into our database. The codesnippets can be found here https://github.com/c-pid/Jenkins_Testscript

### Testcase-models
Based on the proof of concept we worked out to construct the model 'Testcase' using the following attributes:

name:string

time_last_run:DateTime

description:text

status:string (the status of the test, e.g. "FAILED", "PASSED")

path:string

test_type:string (the type of the test, e.g. "AUTOMATIC", "MANUALLY")

### Example for Jenkins results

https://github.com/c-pid/Jenkins_Testscript/blob/master/output.json