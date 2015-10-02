List all users:
`/admin/users.json`

List all attributes of a user, with user fields indexed by an auto-increment integer:
`/admin/users/mustermann.json`
where `mustermann` is the username.

The relation between id, name and description of user fields:
`/admin/customize/user_fields.json`

Listing users by category:
`/admin/users/list/blocked.json`
Where `blocked` is the category. The list of categories ([source](https://github.com/discourse/discourse/blob/5f3ac2a0cb294868a30f746a41a1c98a63756c48/lib/admin_user_index_query.rb#L58-L64)):
- staff
- admins
- moderators
- blocked
- suspended
- pending
- suspect