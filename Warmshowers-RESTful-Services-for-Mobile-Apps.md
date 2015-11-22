**Note that all clients should use the canonical name of the host, www.warmshowers.org, in the URL and also use https. Otherwise the redirect comes back as a 404 error.**

* <a href="#wiki-csrf">CSRF - WIP (/services/session/token)</a>
* <a href="#wiki-login">Log in (/services/rest/user/login)</a>
* <a href="#wiki-logout">Log out (/services/rest/user/logout)</a>
* <a href="#wiki-bylocation">Search for users by location (/services/rest/hosts/by_location)</a>
* <a href="#wiki-bykeyword">Search for users by keyword (/services/rest/hosts/by_keyword)</a>
* <a href="#wiki-userretrieve">Retrieve user object</a>
* <a href="#wiki-userjson">Obtain user info (/user/UID/json) (Deprecated)</a>
* <a href="#wiki-json_recommendations">Read feedback (/user/<uid>/json_recommendations) </a>
* <a href="#wiki-create_feedback">Create feedback (/services/rest/node) </a>
* <a href="#wiki-message_send">Send a private message (not replying to existing) (/services/rest/message/send)</a>
* <a href="#wiki-privatemsg_reply">Reply to privatemsg (/services/rest/message/reply)</a>
* <a href="#wiki-message_unread">Privatemsg unread count (/services/rest/message/unreadCount) </a>
* <a href="#wiki-message_get_all">Retrieve all privatemsgs (/services/rest/message/get)</a>
* <a href="#wiki-message_get_thread">Read privatemsg thread (/services/rest/message/getThread)</a>
* <a href="#wiki-markThreadRead">Mark privatemsg thread read (or unread) (/services/rest/message/markThreadRead)</a>

<a name="csrf"></a>
### CSRF Required with Drupal 7 upgrade in Fall, 2015
Following the upgrade to Drupal 7 all authenticated service calls must contain a valid CSRF header - https://www.drupal.org/node/2012982:
> Note that Services clients using session authentication now should supply a special X-CSRF-Token header with a token that can be retrieved from http://example.com/services/session/token. This is needed for writing HTTP methods calls (POST, PUT, DELETE).

ALL apps should now request a service token from https://www.warmshowers.org/services/session/token immediately after login and before any further service requests. (Login does not require a token, as there's no session. But even a logout requires a token because it's a session activity.)
```
GET /services/session/token
Accept: text/plain
```
To provide a smooth upgrade path from D6 to D7 this request has been included in D6 and responses to both will look the same except that D6 will return a fake token instead. Example response included below.
##### Response
```
Status Code: 200 OK
Content-Type: text/plain
Body: KkSi6vREzVqx_M7Hso52z6u_J9rfKspUF7s3kwxYLZc
```
Apps must now check for a service token as above and include it as an X-CSRF-Token header if one exists:
```
POST /services/rest/XXXXXXXXXX
X-CSRF-Token: {token_value}
```


<a name="login"></a>
### Log in
```
POST /services/rest/user/login
Accept: application/json
POST parameters: username, password
```

Response: JSON with sessid, session_name, and user json object.

This information can then be used to authenticate all following requests by adding the header

```
Cookie: <session_name>=<sessid>
```
<a name="logout" />
### Log out
```
POST /services/rest/user/logout
Accept: application/json
```
Response: 1 (if was logged in) or null (if was not logged in)

<a name="bylocation" />
### Search for users by location
```
POST /services/rest/hosts/by_location
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)`
```
Post parameters:
`minlat
maxlat
minlon
maxlon
centerlat
centerlon
limit`

<a name="bykeyword" />
### Search for users by keyword (city/fullname/username/email)

offset and limit parameters allow paging through the results. The results include a total count.
```
POST /services/rest/hosts/by_keyword
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)`
```
Post parameters:
`keyword
offset
limit`

<a name="userretrieve" />
### Retrieve user info
```
GET /services/rest/user/<UID>
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)`
```

<a name="userjson" />
### Get user info (deprecated, 2014-12-11)
```
GET /user/<uid>/json
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)`
```

<a name="json_recommendations" />
### Read feedback for a user
```
GET /user/<uid>/json_recommendations
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

<a name="create_feedback" />
### Create feedback
(Note: I had to do `drush vset services_node_save_button_trust_referral_resource_create "Submit"` to make this work)
```
POST /services/rest/node
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)`
```

Post parameters:
```
node[type]=trust_referral
node[field_member_i_trust][0][uid][uid]=<username>  (NOTE not the uid, the username instead)
node[field_rating][value]=Postive|Neutral|Negative
node[body]=<body of feedback>
node[field_guest_or_host][value]=Guest|Host|Met Traveling|Other
node[field_hosting_date][0][value][year]=<year>
node[field_hosting_date][0][value][month]=<numeric month, 1-12>
```

<a name="message_send" />
### Send a new privatemsg (not replying)

```
POST /services/rest/message/send
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)`
```

Post parameters:
````
recipients=comma-delimited set of username(s) [Not UID]
subject=
body=
```

<a name="privatemsg_reply" />
### Privatemsg reply (reply to thread)
```
POST /services/rest/message/reply
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```
Parameters
thread_id=
body=


<a name="message_unread" />
### Message unreadCount
```
POST /services/rest/message/unreadCount
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

<a name="message_get_all" />
### Privatemsg get (all)
```
POST /services/rest/message/get
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

<a name="message_get_thread" />
### Privatemsg getThread (a single thread)
```
POST /services/rest/message/getThread
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

Parameters
thread_id=

<a name="markThreadRead" />
### Privatemsg markThreadRead (or optionally unread)
```
POST /services/rest/message/markThreadRead
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

Parameters
thread_id=
status=\[0|1\] (OPTIONAL, defaults to 0==READ. 1 means UNREAD)

### Drupal 7 Privatemsg Messages API Changes

** experimental, not in effect yet **

Access inbox:
GET /services/rest/message

Access a single message:
GET /services/rest/message/MESSAGE_ID

Create a new message thread (if *thread_id* is empty) or reply to a thread (if *thread_id* is provided)
POST /services/rest/message

with 
- body
- recipients (username)
- subject
- thread_id

