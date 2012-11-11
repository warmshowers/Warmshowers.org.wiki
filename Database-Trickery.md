Somethings there are things that can be done through the database and no other way. These cannot be recommended because they can be a disaster. But here are some recipes.

### Member deletes self in order to combine two accounts

* Assign old feedback nodes to the new user: `update content_type_trust_referral set field_member_i_trust_uid=28315 where field_member_i_trust_uid=4409;`
* Set the new user to the original join date with user/`<uid>`/admin


