# Bug Tracking Report

**1\. Bug Tracking**

As noted in the testing plan, bugs will be tracked through GitHub issues when found through automated and manual testing. Every bug will have its own issue created and while be linked to the feature it is associated with. Each bug will be placed in the project backlog to be sorted into the appropriate sprint if the bug is chosen to be fixed.

When the issue is created in GitHub, the issue should be tracked with the [BUG] prefix in the issue title, as well as having the "bug" tag assigned to them for better visibility so that reported bugs are not missed.

The bugs should be properly assigned to a developer when it is selected to be looked at over the course of the sprint. The whole team is responsible for fixing bugs and will not be limited to the people who have written the feature to improve literacy of the code among the entire team.

**2\. Bug Classification**

The bugs will be labelled based on how critical they are to the requirements or how visible they are to the users or how often the bugs occur. They will be categorized with the following labels:

> High: these bugs have high priority, high severity

> Medium: low severity, high priority

> Low: high severity, low priority

> Won't Fix: low severity, low priority

These labels should all be assigned on the moment of bug creation, in order to know the level of urgency that must be used when dealing with the bug. High priority bugs should likely be fixed during the current sprint, while others are up to the team to decide when to move them from the backlog.

These labels are not fixed but can be changed if the bug is reviewed and deemed to be more or less important. When reassigning a bug label, the bug should be moved back into the backlog and concerned parties such as the developer fixing the bug, the bug reporter and anyone else involved in the feature should be informed.

The bugs shall also be further categorized according to a status. This status is designed to more clearly track whether a bug is pending, in progress, blocked, in review, or done. Bugs with the "Won't fix" label can automatically be reported as "done" while the others are to be sorted and updated by the developer assigned to them. This status can be tracked through GitHub and through the "Current Tracked Bugs" table that can be seen below.

**3\. Bug Fix Acceptance**

When a developer judges that a bug in progress is fixed, it should be moved to the review phase. During this phase, at least 2 other developers from the team should verify that the bug has indeed be fixed and shows the correct behaviour. The person who reported the bug should always be included in the review of the bug. When the bug has been fixed, all new and previous software tests should also pass.

**4\. Current Tracked Bugs**

<table style="width:100%">
  <tr>
    <th>Issue No</th>
    <th>Description</th>
    <th>Classification</th>
    <th>Status</th>
  </tr>
  <tr>
    <td><a href="https://github.com/nasaku898/soen390-team08/issues/47">47</a></td>
    <td>After successful login, it doesn't redirect to home page. Solution, put authenticated state in redux container such that it will refresh the routing.</td>
    <td>High</td>
    <td>Done</td>
  </tr>
<tr>
     <td><a href="https://github.com/nasaku898/soen390-team08/issues/71">71</a></td>
    <td>Unit test on authentication service failing</td>
    <td>Medium</td>
    <td>Done</td>
  </tr>
<tr>
     <td><a href="https://github.com/nasaku898/soen390-team08/issues/49">49</a></td>
    <td>Right now, whether you succeed to register or not, the backend always return a status 200.
In addition, the default console log message is always "email already exist", maybe specify exactly what the error is.</td>
    <td>Medium</td>
    <td>Done</td>
  </tr>
 <tr>
     <td><a href="https://github.com/nasaku898/soen390-team08/issues/69">69</a></td>
    <td>Database encoding issue causing test to fail</td>
    <td>Low</td>
    <td>Done</td>
  </tr>
 <tr>
     <td><a href="https://github.com/nasaku898/soen390-team08/issues/95">95</a></td>
    <td>User can access order and inventory page without logging in and user not redirected when inactive</td>
    <td>High</td>
    <td>Done</td>
  </tr>
 <tr>
     <td><a href="https://github.com/nasaku898/soen390-team08/issues/122">122</a></td>
    <td>User should not be able to change their own role</td>
    <td>Low</td>
    <td>Done</td>
  </tr>
 <tr>
     <td><a href="https://github.com/nasaku898/soen390-team08/issues/107">107</a></td>
    <td>Implement system timezone</td>
    <td>Low</td>
    <td>Done</td>
  </tr>
 <tr>
     <td><a href="https://github.com/nasaku898/soen390-team08/issues/125">125</a></td>
    <td>Login page UI "bouncing" when page is zoomed out</td>
    <td>Low</td>
    <td>Done</td>
  </tr>
 <tr>
     <td><a href="https://github.com/Manraj45/soen390-team08/issues/159">159</a></td>
    <td>Duplicates value in the account receivable</td>
    <td>High</td>
    <td>Done</td>
  </tr>
 <tr>
     <td><a href="https://github.com/Manraj45/soen390-team08/issues/151">151</a></td>
    <td>Account payable displaying component id instead of transaction item id</td>
    <td>High</td>
    <td>Done</td>
  </tr>
<tr>
     <td><a href="https://github.com/Manraj45/soen390-team08/issues/176">176</a></td>
    <td>Account payable showing the quantity in stock and not the quantity bought</td>
    <td>High</td>
    <td>In progress</td>
  </tr>
<tr>
     <td><a href="https://github.com/Manraj45/soen390-team08/issues/148">148</a></td>
    <td>Negative quantity are accepted in order bike</td>
    <td>High</td>
    <td>Done</td>
  </tr>
<tr>
     <td><a href="https://github.com/Manraj45/soen390-team08/issues/149">149</a></td>
    <td>Order component accept quantity of 0 in frontend</td>
    <td>High</td>
    <td>Done</td>
  </tr>
<tr>
     <td><a href="https://github.com/Manraj45/soen390-team08/issues/150">150</a></td>
    <td>Order component and bike quantity field is inconsistent</td>
    <td>High</td>
    <td>Done</td>
  </tr>
<tr>
     <td><a href="https://github.com/Manraj45/soen390-team08/issues/182">182</a></td>
    <td>When token dies and try to make a request, backend crashes</td>
    <td>High</td>
    <td>In progress</td>
  </tr>
<tr>
     <td><a href="https://github.com/Manraj45/soen390-team08/issues/183">183</a></td>
    <td>When authentication token fails the user is not redirected to login page</td>
    <td>High</td>
    <td>Done</td>
  </tr>
Order component accept quantity of 0 in frontend
</table>