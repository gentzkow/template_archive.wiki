Any issue that involves substantial changes to code should be peer reviewed by at least one other lab member, typically an RA. It is ultimately up to the assignee's discretion whether or not to send the issue for peer review.

The pull request description should @-reference the peer reviewer and provide instructions that define the scope of the peer review along with any information the reviewer will need to execute it efficiently.

The job of the peer reviewer is to verify that:
   *  The deliverable is clear, complete, and conforms to the standards [here](XXX)
   *  Files committed to the repository conform to our organizational and code style rules 
   *  Empirical and theoretical results are clear and appear correct

It is not typically the job of the peer reviewer to go over every detail of the output and every line of code. While commenting on fine points of code style from time to time is fine, for example, this should not be the primary content of the peer review. When requesting peer review the assignee can request feedback in addition to the above: e.g., particular code or results that need a careful check. 

All peer review comments should be made on the pull request itself, not on the original issue. Revision to the code and other files in the repository as part of the peer review process shall be made in the original issue branch (`issueXXX_description`). The pull request will automatically track changes made in the branch.