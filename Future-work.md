Implement completed tickets whose tests fail should be highlighted.

The activity could be connected to the testcases, so that it is possible to see, what builds were good and what they implemented.

It should be possible to differentiate between "failed" and "not yet implemented" for the status of a testcase. Therefor, you have to parse the errorreport for every testcase.

- make testcases Redmine conformable (Alex)

- from Jenkins hook into Redmine (Nils)

- highlight closed issues with failed testcases

- link to branches to detect if branches works well or not

- show "not yet implemented"

- translations

- rspec testcases

- alternative continuous integration server

- button "create and continue" for creating a new testcase