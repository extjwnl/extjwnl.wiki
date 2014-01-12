# Principles

In creating issues, follow these principles (adopted from [Mozilla Developer Center](https://developer.mozilla.org/en/Bug_writing_guidelines))

 * Be precise
 * Be clear - explain it so others can reproduce the bug
 * One bug per report
 * No bug is too trivial to report - small bugs may hide big bugs
 * Clearly separate fact from speculation

# Preliminaries 

   1. Reproduce your issue using a recent build or better [the latest source code](https://github.com/extjwnl/extjwnl/), to see whether it has already been fixed.
   2. [View Issues](https://github.com/extjwnl/extjwnl/issues) to see whether your issue has already been reported ([tutorial](http://www.mozilla.org/quality/help/screening-duplicates.html)).

# Reporting a New Bug

If you have reproduced the bug in a recent build and no-one else appears to have reported it, then:

  1. [Create new issue](https://github.com/extjwnl/extjwnl/issues/new)
  2. Fill out the form.

## Summary
How would you describe the bug, in approximately 60 or fewer characters?

A good summary should quickly and uniquely identify a bug report. It should explain the problem, not your suggested solution.

 * Good: "Cancelling a File Copy dialog crashes File Manager"
 * Bad: "Software crashes"
 * Bad: "Browser should work with my web site"

## Details
Include the details of your problem report, such as
 * more detailed restatement of the summary
 * Steps to Reproduce: Minimized, easy-to-follow steps that will trigger the bug. Include any special setup steps.
   * Configuration. Specify whether you use default configuration or otherwise attach your configuration, include your WordNet configuration.
   * Input. Describe your input, or if possible, attach a minimal input files which reproduce the bug.
 * Actual Results: What extJWNL did after performing the above steps.
   * did it run and gives wrong results?
   * did it crash?
 * Expected Results: What the application should have done, were the bug not present.
 * Build Date & Platform: Date and platform of the build in which you first encountered the bug.
 * Additional Information: Any other useful information.

For crashing bugs attach a log file. It is useful to set logging level to `debug` before reproducing. This will create a log file with a maximum amount of details.

## Attachments
You can supply relevant files to a bug report. Debugging information more than 20 lines long should be supplied this way. Also, if you have an input files that demonstrates the bug, you should provide that. 

# Tutorials

**Submitting a quality bug report greatly increases chances of it being fixed**. Check these links on how to write good bug reports:
 * [How to Report Bugs Effectively](http://www.chiark.greenend.org.uk/~sgtatham/bugs.html)
 * [Bug Life Cycle and Reporting Guidelines](http://www.chromium.org/for-testers/bug-reporting-guidelines)
 * [Bug reporting guidelines](http://webkit.org/quality/bugwriting.html)
 * [Bug Reporting Best Practices](http://developer.apple.com/bugreporter/bugbestpractices.html)