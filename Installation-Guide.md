This guide covers basic setup of MDX2JSON project and describes installation troubleshooting process.
If something is unclear, please file an [issue](https://github.com/intersystems-ru/Cache-MDX2JSON/issues/new).

### Variables
`localhost:57772` - server:webport
`mdx2json` - Namespace, where we would install MDX2JSON project  
`/mdx2json` - Web application name
`web` - пuser, with access to mdx2json  
`_SYSTEM` - administrator with %All role  
`samples` - target namespace with dashboards and pivots

### Basic setup
Comprehensive description can be found [here](https://github.com/intersystems-ru/Cache-MDX2JSON). Follow [Installation](https://github.com/intersystems-ru/Cache-MDX2JSON#installation) or [Installation without fs access to server](https://github.com/intersystems-ru/Cache-MDX2JSON#installation-without-fs-access-to-server) or [Offline Installation](https://github.com/intersystems-ru/Cache-MDX2JSON#offline-installation) instructions. Note [additional installation parameters](https://github.com/intersystems-ru/Cache-MDX2JSON#additional-installation-parameters).

Note:
- Installation must be done by user with `%All` role
- Installation into new, unexisting namespase (would be created during install automatically) is strongly preferable
- Optional parameters `User` and `Password` would create user with all necessary roles, please use

On install fail copy error output and run install again. If the problem persists, create an [issue](https://github.com/intersystems-ru/Cache-MDX2JSON/issues/new) and do an install manually, use following [steps](https://github.com/intersystems-ru/Cache-MDX2JSON#installation).

### Initial checks
Open `http://localhost:57772/mdx2json/Test?Debug`  
[Sample output](https://github.com/intersystems-ru/Cache-MDX2JSON/wiki/Test-Debug-output)

Errors:

- 401 - if your browser does not provide authentication box, use REST client and add Authorization header. Alternatively set only `Unauthenticated` access method in `/mdx2json` web app (and add required roles)
- 403 - user does not have permissions to access `mdx2json` namespace
- 404 - check that webapp exists and url is correct

### Permissions check
Open `http://localhost:57772/mdx2json/Test?Debug`  
Check the following json properties
- Mappings->Mapped contains namespace list, where mdx2json package is availible, check that `samples` namespace is there, add mapping manually, if not
- Access: there must be 4 properties with 1 values, if something has 0 value add access to that procedure/table
- User: there must be expected `web` user

### Permissions check in target namespace
Open `http://localhost:57772/mdx2json/Test?Debug&Namespase=samples`

- 403 - user does not have permissions to access `samples` namespace
- - Access: there must be 4 properties with 1 values, if something has 0 value add access to that procedure/table. This must be done for each namespace you want to access

### Check cube access
User `web` дmust have access to:
- Cube fact table
- Listing tables

### Check %SYS access
User `web` (or web app) must have the following priveleges:
- `%Admin_Secure:U` 
- `%DB_CACHESYS:RW`

If you followed all the steps, MDX2JSON must be in working order.