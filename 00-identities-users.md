## Identities & Users
### Exercise 
- Group & users with pre-assigned roles
- Security restriction w MFA & device restriction
- Allow self-service reset pwd
- Lifecycle: 
  - add new Lead, add new Dev
  - promote Dev to Lead
  - remove old Lead
- Groups: 
  - Owners: entra dir role
  - Part-time Owners: RBAC


### Impl
- Group + role -> invite users
- Assign subscription RBAC, can view subscription for sure
- Try log in as 1 Owners -> no subscription
- Trial for P1
  - can assign Entra role (different w RBAC role) -> Global Administrator
  - per user MFA
- Entra Role (like Global Admin, etc.,) won't provide permission to resources by default, need to 'Enable' that on the Group first, or manually grant by the Tenant owner.

### Note
- Distinguish Free, ID Governance, P1, P2, Entra Suite

| Plan           | Free | ID Governance                                                                        | P1   | P2        | Entra Suite |
| :------------- | :--- | :----------------------------------------------------------------------------------- | :--- | :-------- | :---------- |
| What's covered |      | - Lifecycle, like the activate button in MYOB <br> - Separate add-on on top of P1/P2 |      |           |             |
| Per-User MFA   | ✓    | ✓                                                                                    | ✓    | ✓         | ✓           |
| Entra Role     | x    | not check                                                                            | ✓    | not check | not check   |
| RBAC Role      | ✓    | ✓                                                                                    | ✓    | ✓         | ✓           |

- Distinguish **RBAC vs Entra roles**
- What is 'App Registration', seen this usually
- What resource can't move between sub/rg
- Admin unit vs Groups
- Service Principal vs Managed Identity