## Role-Based Permissions Reference

This table shows the **default permissions** assigned to each role. Users can have **multiple roles**, and per-user overrides are possible via the `user_permissions` table.

### Default Permissions by Role

| Role | Default Permissions |
|------|-------------------|
| **Admin** | All permissions, including admin-only actions (`user_create`, `user_modify`, `user_delete`, `user_grant_permissions`) |
| **Advisor** | `view_assigned_students`, `edit_degree_plan`, `enrollment_reporting`, `comment_create`, `comment_edit`, `comment_delete` (assigned students only) |
| **Student** | `view_own_data`, `comment_create`, `comment_edit`, `comment_delete` (own comments only) |
| **Accounting** | `enrollment_reporting`, `graduation_reporting` |

---

### Permission Definitions

| Permission Name | Definition |
|-----------------|------------|
| `view_all_students` | Access to view all student data in the system |
| `view_assigned_students` | Access to view only students assigned to the advisor |
| `view_own_data` | Access to view own student data only |
| `edit_degree_plan` | Permission to add or remove courses in a student’s degree plan |
| `comment_create` | Permission to create comments on a degree plan |
| `comment_edit` | Permission to edit comments created by the user (or any, depending on role) |
| `comment_delete` | Permission to delete comments: students can delete their own; advisors can delete comments for assigned students; admins can delete any comment |
| `enrollment_reporting` | Permission to generate enrollment reports |
| `graduation_reporting` | Permission to generate graduation reports |
| `user_create` | Permission to create new user accounts (admin only) |
| `user_modify` | Permission to modify existing user accounts (admin only) |
| `user_delete` | Permission to remove user accounts (admin only) |
| `user_grant_permissions` | Permission to grant or revoke permissions for any user (admin only) |

---

### Role & Permission Mechanics

1. **Multiple Roles**  
   - Users can have multiple roles via the `user_roles` table.  
   - Permissions are **aggregated** from all assigned roles.  

2. **Per-User Overrides**  
   - The `user_permissions` table allows admins to **grant extra permissions** or **revoke specific permissions** for individual users, regardless of roles.  
   - `grant_or_revoke = TRUE` → grants an additional permission.  
   - `grant_or_revoke = FALSE` → revokes a permission, even if a role grants it.

3. **Scoped Permissions**  
   - Some permissions are **restricted to assigned students**, such as advisors’ access to student data or comments.  
   - The application enforces these restrictions using relationships defined in the `advising_relations` table.