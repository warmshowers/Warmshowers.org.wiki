Somethings there are things that can be done through the database and no other way. These cannot be recommended because they can be a disaster. But here are some recipes.

### Member deletes self in order to combine two accounts

* Assign old feedback nodes to the new user: `update content_type_trust_referral set field_member_i_trust_uid=28315 where field_member_i_trust_uid=4409;`
* Set the new user to the original join date with user/`<uid>`/admin

### Feedback is associated with rfay instead of the actual user

This is caused by the feedback view, which users the node_revisions table. If user 1 (rfay) updates feedback ( to edit it for some reason) it creates a new node_revisions table with rfay as the editor. From issue #208: https://github.com/rfay/Warmshowers.org/issues/208

Detect the issue with
```
SELECT nr.nid,nr.vid,nr.uid noderev_uid, n.uid node_uid,n.type FROM node_revisions nr, node n WHERE nr.nid=n.nid AND nr.vid=n.vid AND type="trust_referral" AND nr.uid <> n.uid AND n.uid <> 0;
```

Fix it with:
```
UPDATE node_revisions nr, node n SET nr.uid = n.uid WHERE n.type="trust_referral" AND nr.vid=n.vid AND n.nid=nr.nid AND nr.uid <> n.uid AND n.uid <> 0;
```
### Query big days in user creation

```
select from_unixtime(created, '%Y-%m-%d') as reg_date, count(*) from users group by reg_date having count(*) > 20 order by count(*) desc limit 20 
```

Recent counts:
```
select from_unixtime(created, '%Y-%m-%d') as reg_date, count(*) from users group by reg_date desc limit 40;
```

Total counts by week:
```
echo "select count(*), year(from_unixtime(created)) year, yearweek(from_unixtime(created)) yearweek 
from users group by yearweek order by yearweek;" | mysql warmshowers >/tmp/yearweek_report.txt
```
### Looking for users with most feedback

This query searches for the members in Nevada with the most feedback.
```
select count(*) count, uid, name from content_type_trust_referral tr right join users u on 
tr.field_member_i_trust_uid = u.uid inner join user_location l on u.uid=l.oid where l.country="us" and 
l.province="nv" group by u.uid order by count desc limit 20
```


### Fixing members marked unresponsive

There is a [view of members marked unresponsive](http://www.warmshowers.org/admin/user/flagged_unresponsive).

The actual counts are maintained in the flag_count table. To get the unresponsive count:

`SELECT * FROM flag_counts WHERE fid=4 AND content_id=1165;`

To update the unresponsive count:

`UPDATE flag_counts SET count=0 WHERE fid=4 AND content_id=1165;`

If one of the markings is bogus or to be removed, it could be removed with

`DELETE FROM flag_content fc WHERE fc.uid = (flagging_uid) AND AND fc.fid=4 AND fc.content_id = (target/flagged uid);`

But of course you'd want to look at it first:

```
SELECT fc.fcid, fc.fid, content_id target_user, fc.uid flagging_user FROM flag_content fc, users u 
WHERE fc.content_id = u.uid AND fc.fid=4 AND u.name="some_flagged_username";
```

If you really have to see who and when marked somebody unresponsive:
```
SELECT fcid,fid,content_id AS target_uid, uid AS flagging_id, from_unixtime(timestamp) AS ts FROM flag_content WHERE fid=4 AND content_id=some_uid;
```

### Member counts by country
```
echo "SELECT g.continent Continent, l.country Country, g.name, count(*) 'WS Members' from users u, wsuser w, user_location l, geonames_countryinfo g WHERE u.uid = l.oid AND u.uid = w.uid and l.country=g.iso_alpha2 AND u.status  AND ! w.isstale AND ! w.isunreachable group by g.continent, g.name;" | mysql warmshowers >~/tmp/member_counts.txt
```

### Member counts by chosen language
```
select language,count(*) number from users group by language order by number desc;
```

### Excluding a message from the responsiveness count

Find the thread_id (the end of the URL when you visit the thread)
Find the recipient userid

This relies on the magic of 'deleted' being set to '1'.
```
UPDATE pm_index pi SET deleted=1 WHERE pi.recipient=<uid> AND pi.thread_id=<thread_id>;
```