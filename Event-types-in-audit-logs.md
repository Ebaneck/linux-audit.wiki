This file has a list of audit events that occur in audit logs. We can base our search based on this events.

**Event type documented by elasticsearch**
anonymous_access_denied, authentication_failed, realm_authentication_failed, access_granted, access_denied, tampered_request, connection_granted, connection_denied, system_access_granted, authentication_success, run_as_granted and run_as_denied.

Things we will want to answer in the audit logs:

who did it (actor)?
what did they do (action)?
when did they do it (@timestamp)?
how did they do it (how)?
to whom did they do it (thing)? if possible
what was the outcome (result)?.  if possible