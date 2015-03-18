# Issue Progress

You can query the test progress of an issue for example with
* `http://localhost:8080/redmine/issues/23/progress`

The output looks like this:
```javascript
{"PASSED":1,"FAILED":1}
```
Meaning that one test has failed and one test has passed.

# Testcases

Testcases are part of a project, they may be imported from Jenkins or they may be created manually.

TODO: Make some screenshots of testcases in RedJenkins

This is an example of the JSON representation of the tree structure of testcases. You can get an example like this by requesting your redmine server with for example:
* `http://localhost:8080/redmine/projects/blatest/testcases`
* containing the HTTP header `Accept: application/json`
In order to do that, you usually need some tool in order to add the custom HTTP header (for example Firefox' RESTClient).

The output is like this:
```javascript
 {"somepackage":
      {"name": "somepackage",
       "type": "package",
       "status": {"passed": 1, "failed": 1},
       "content":
           {"Someclass":
                {"name": "Someclass",
                 "type": "class",
                 "status": { "passed": 1 },
                 "content":
                     {"somemethod":
                          {"name": "somemethod",
                           "status": "passed",
                           "type": "method",
                           "content":
                               {"path": "somepackage.Someclass",
                                "status": "PASSED",
                                "name": "somemethod",
                                "id": 1,
                                "time_last_run": "2015-03-12T23:00:00.000Z",
                                "description": "3peter",
                                "test_type": "AUTOMATIC"}}}},
           "Otherclass":
               {"name": "Otherclass",
                "type": "class",
                "status": { "failed": 1 },
                "content":
                     {"someothermethod":
                          {"name": "someothermethod",
                           "status": "failed",
                           "type": "method",
                           "content":
                               {"path": "somepackage.Otherclass",
                                "status": "FAILED",
                                "name": "someothermethod",
                                "id": 2,
                                "time_last_run": "2015-03-17T23:00:00.000Z",
                                "description": "asgasg",
                                "test_type": "AUTOMATIC"}}}}}}}
```
