# XMPP Backend

## NOTE: dnspython
dnspython is not in nfty's dependencies. It is necessary to read SRV records to determine the hostname from the JID. However, you can simply use the hostname option instead.

## Config Options
 * jid
 * password
 * recipient
 * hostname (Optional, if not from jid, ommiting will require installing dnspython)
 * port (Optional)
 * path_to_certs (Optional)
 * mtype (Optional, 'chat' required for Google Hangouts)
 * debug (Optional, set to 1 to enable)