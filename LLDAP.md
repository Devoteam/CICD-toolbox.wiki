# LLDAP
In order to have the basic user to group mapping, and to prevent having to implement a complete org chart, the CICD Toolbox uses a [Lightweight LDAP server](https://github.com/nitnelave/lldap) with minimal configuration. 

Based upon a generic IT organization the following groups are created, each with a single user:

| Domain         | Group       | User  |
|----------------|-------------|-------|
| Applications   | App_Ops
|                | App_Dev
| Campus         | campus_ops_oper  | campusoper    |
|                | campus_ops_spec  | campusspec    |
|                | campus_dev_lan   | campusdevlan  |
|                | campus_dev_wifi  | campusdevwifi |
| WAN            | wan_ops_oper     | wanoper       |
|                | wan_ops_spec     | wanspec       |
|                | wan_dev_core     | corearcitect  |
|                | wan_dev_edge     | edgedesigner  |
| Datacenter     |
| WAN        |
| Field Services |
| IAM            |
| Office         |
| Security       |
| Systems        |
| Tooling        |