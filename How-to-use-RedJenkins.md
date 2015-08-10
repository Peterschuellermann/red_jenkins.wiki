### Tab: Testcases

In this tab, you have an overview over all testcases - automatic an manual ones. 

**Automatic testcases**

Automatic testcases are testcases you programmed. When executed, their state is automatically updated in the redmine. 

**Manual testcases**

These are testcases that aren't tested automatically. You have to test them manually, one by one. 
They can be created in the testcases-tab clicking on "Create a new manual testcase". You have to give them a name, a description, and a path where they are saved. Don't write the description too short and choose a convenient path! 

When you tested a manual testcase, you have to update the state in the redmine. This can be done in the issues-tab when you assigned your testcase to a storycard. If your testcase failed, you can also add an error-report, so that your teampartners know how/why it failed.

### Tab: New Issue

The RedJenkins-Plugin adds the possibility to create storycards and to assign testcases to them. A storycard is an issue with the tracker "storycard". So if you want to create a new storycard, go to the tab "New Issue".
Then select "storycard" as tracker and add all the important information like name, description, etc.

At the bottom of the page, you can add testcases to your storycard. Choose all the testcases you need and use the arrows to move them to the box on the right. When you created a storycard, it can be found in the tab "Issues".

### Tab: Issues

When you click on the tab "Issues", you'll find an overview over all storycards and other issues that you've created yet. If you added testcases to your storycards, the test progress will be displayed on the right. This gives you an overview how much of the assigned testcases passed.

Clicking on the subject of one issue, you are guided to an overview of this issue. There you find some info about it and lists of all assigned automatic and manual testcases.