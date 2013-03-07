Things apps need to do:

* <a href="#wiki-login">Log in</a>
* <a href="#wiki-logout">Log out</a>
* <a href="#wiki-bylocation">Search for users</a>
* Obtain user info
* Contact users (using mail [currently] or privatemsg [soon?])
* Read recommendations
* Create recommendations
* Email contact (if we stay on the same track as current)
* Privatemsg unread count
* Create a privatemsg contact message
* Read privatemsg thread
* <a href="#wiki-markThreadRead">Mark privatemsg thread read (or unread)</a>
* Read privatemsg all
* Reply to privatemsg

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

<a name="bylocation" />### Search for users by location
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

### Get user info
```
GET /user/<uid>/json
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)`
```

### Read recommendations for a user
```
GET /user/<uid>/json_recommendations
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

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
node[body]=<body of recommendation>
node[field_guest_or_host][value]=Guest|Host|Met Traveling|Other
node[field_hosting_date][0][value][year]=<year>
node[field_hosting_date][0][value][month]=<numeric month, 1-12>
```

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

### Message unreadCount
```
POST /services/rest/message/unreadCount
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

### Privatemsg get (all)
```
POST /services/rest/message/get
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

### Privatemsg getThread
```
POST /services/rest/message/getThread
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

Parameters
thread_id=

### Privatemsg markThreadRead (or optionally unread)
```
POST /services/rest/message/markThreadRead
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

Parameters
thread_id=
status=[0|1] (OPTIONAL, defaults to 0==READ. 1 means UNREAD)


### Privatemsg reply (reply to thread)
```
POST /services/rest/message/reply
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```
Parameters
thread_id=
body=



### Contact a member by email (deprecated - just sends a PM)
```
POST /services/rest/contact/contact
Accept: application/json
Cookie: <session_name>=<sessid>  (obtained from login)
```

Parameters
```
uid=<uid of member to contact>
subject=
message=
```

Response: JSON array with status=true OR a 406 error (for invalid user, etc.)