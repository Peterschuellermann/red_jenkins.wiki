##TODO:
- Refactoring so everything meets the same style guidelines
design style guidelines >.<

###Features that have yet to be implemented

+-+-+

There are a lot of ideas what could be added to the project. For example it would be nice to add a third state "not yet implemented" to the testcases. At the moment, new testcases start with the default-value "failed". Also it could be helpful to highlight testcases that once were completed, but failed again afterwards. Another idea is to connect the testcases to the activity, so that one can see which builds were more successful than others. A button "create and continue" should be added where a new testcase can be created, because the other pages in redmine have such buttons too.
There should be translations, so that when the language is changed, the plugin-parts are in the same language as the rest. It is very important to add rspec tests to the project (to test the project, not the testcases in the redmine).

+-+-+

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