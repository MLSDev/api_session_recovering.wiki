Welcome to the api_session_recovering wiki! 😼

### Q: do we send sms or email for password restoring? 

Depending on params U are passing - it can sent email with link or sms with code.

### Q: How can I use my own Base/Application controller? 

use `controller_to_inherit_from`

### Q: What if my users are not stored in `users` table? 

see `users_table_name` configuration

### Q: how can I configure twillio?

See initializer first.

Also, its supposed that there are 2 env variables

- TWILIO_SID
- TWILIO_TOKEN

