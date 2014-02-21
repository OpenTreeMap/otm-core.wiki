### User Endpoint

User information is available to administrators of a tree map who have management access. 

The endpoints to use are http://www.opentreemap.org/nameofmap/management/user_csv/ and http://www.opentreemap.org/nameofmap/management/user_json/

They both take query parameters of 'minJoinDate' and 'minEditDate', which filter respectively on users who have joined after 'minJoinDate' and users who have edited anything after 'minEditDate'.  The format for both is '2014-02-14 16:50:30'

So to get all users who joined after Jan 1st 2014 and edited after Feb. 1st 2014, the url would be something like:

http://www.opentreemap.org/nameofmap/management/user_json/?minJoinDate=2014-01-01 00:00:00&minEditDate=2014-02-01 00:00:00

Which when URL-encoded looks like http://www.opentreemap.org/nameofmap/management/user_json/?minJoinDate%3D2014-01-01%2000%3A00%3A00&minEditDate%3D2014-02-01%2000%3A00%3A00

Note that these URLs have the '?' character after the '/'

Also, the endpoint is only accessible by map administrators with management access, so the service consuming this will need a cookie from a logged in administrator.