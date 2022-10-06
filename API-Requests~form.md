# /api/forms/create
### Description
Creates a new form.
### Inputs
 * @param {string} session_id (body, required) user's session id
 * @param {string} name (body, required) form name
 * @param {string} time (body, required) form's estimated time
 * @param {string} url (body, required) url to form

### Returns
```
{ ok: 1 }
```