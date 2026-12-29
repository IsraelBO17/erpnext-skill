---
name: erpnext-frappe-dev
description: Security-focused Frappe Framework development reference for building ERPNext v16 apps. Use when creating custom DocTypes, controllers, hooks, REST APIs, form scripts, background jobs, or any Frappe/ERPNext development. Contains full API documentation for Document, Database, Controllers, Hooks, REST API, Form Scripts, Testing, and common patterns.
license: MIT
metadata:
  author: openclaw
  version: "1.1.0"
---

# Frappe Framework Development Reference

Reference for building applications on Frappe Framework / ERPNext **v16**. Anything that only applies to v15 is labelled.

## Security Rules (always apply)

These rules override any example in this skill. Apply them without being asked.

1. **Check permission on the specific record.** `frappe.whitelist()` only requires a login, and portal customers have logins. `frappe.get_doc(doctype, name)` does not check permissions. In every whitelisted method, call `doc.check_permission("read")` (or `"write"`, `"submit"`, `"delete"`) after `get_doc`, or `frappe.has_permission(doctype, "read", name, throw=True)` before querying.
2. **Return only the fields the caller needs.** `doc.as_dict()` also returns fields hidden by permission level.
3. **Use `frappe.get_list` for anything a user will see.** `get_all`, `get_value`, `frappe.db.sql` and the query builder skip permissions.
4. **Never use `ignore_permissions=True` in code a user can reach.** Keep it for trusted system code (patches, scheduled jobs), with a comment saying why.
5. **Never pass user input straight into a document.** Copy allowlisted fields only, and set `doctype` last so the input cannot replace it.
6. **Always parameterise SQL.** Pass values separately. Never build queries with f-strings, `.format()`, `%` or `+`. Check dynamic column names against an allowlist.
7. **Upload files as private** (`is_private=1`) unless they are meant to be public. Public files open without a login.
8. **Ask the developer before using `allow_guest=True`.** Guest methods need a rate limit, input validation and a minimal response.
9. **Restrict methods that change data to `methods=["POST"]`,** and add type annotations to every whitelisted argument.
10. **Sign webhooks.** Enable the secret on outgoing ones. Verify the signature before reading incoming ones.
11. **Escape user data before showing it as HTML:** `frappe.utils.escape_html` in both Python and JavaScript. `frappe.msgprint` renders HTML.
12. **Enforce rules on the server.** Hidden or read-only fields and client-side `validate` are not security controls.
13. **Keep secrets out of code.** Use `site_config.json` or Password fields, and never log them.
14. **Verify before using.** Check that an import, method or field exists in the installed version.

For each new endpoint, write a test that calls it as a user without access and expects `frappe.PermissionError`.

## When to Use This Skill

Use this skill when:
- Creating a new Frappe/ERPNext custom app
- Building DocTypes and controllers
- Writing hooks for customization
- Implementing REST APIs
- Creating form scripts (client-side JS)
- Writing background jobs
- Building integrations with external services
- Any ERPNext/Frappe development work

## Quick Start

### Create an App
```bash
bench new-app my_app
bench --site mysite install-app my_app
```

### Key Files
- `hooks.py` — App-level configuration and event handlers
- `{doctype}.py` — Python controller (server-side logic)
- `{doctype}.js` — Form script (client-side logic)
- `{doctype}.json` — DocType definition

## Documentation Index

| Reference | Contents |
|-----------|----------|
| `reference/frappe-framework-complete.md` | **MAIN REFERENCE** — Full API docs for Document, Database, Controllers, Hooks, REST API, Form Scripts, Testing |
| `reference/document-api.md` | Document CRUD operations |
| `reference/database-api.md` | Database queries and transactions |
| `reference/hooks-reference.md` | hooks.py configuration |
| `reference/rest-api.md` | REST API endpoints |
| `reference/form-scripts.md` | Client-side JavaScript |
| `reference/index.md` | ERPNext module documentation index |
| `reference/accounting/` | Accounting module reference |
| `reference/stock/` | Inventory/Stock module reference |
| `reference/manufacturing/` | Manufacturing module reference |
| `reference/crm/` | CRM module reference |
| `reference/hr-payroll/` | HR & Payroll module reference |
| `reference/api/` | REST & Developer API reference |

## Core Concepts Summary

### DocType = Model
```python
# DocType "Customer" creates:
# - Database table `tabCustomer`
# - Python controller customer.py
# - Form script customer.js
```

### Document = Instance
```python
doc = frappe.get_doc("Customer", "CUST-001")
doc.customer_name = "Updated Name"
doc.save()
```

### Controller = Business Logic
```python
class Customer(Document):
    def validate(self):
        if not self.email_id:
            frappe.throw("Email required")
    
    def on_submit(self):
        self.create_linked_records()
```

### Hooks = App Configuration
```python
# hooks.py
doc_events = {
    "Sales Order": {
        "on_submit": "my_app.events.on_sales_order_submit"
    }
}
```

## API Quick Reference

### Document Operations
```python
frappe.get_doc(doctype, name)           # Get document
frappe.new_doc(doctype)                 # Create new
doc.insert()                            # Insert to DB
doc.save()                              # Update in DB
doc.delete()                            # Delete
doc.db_set(field, value)                # Direct DB update, skips validation
doc.check_permission("read")            # Raise if the user lacks access
```

### Database Queries
```python
frappe.db.get_list(doctype, filters, fields)  # With permissions
frappe.db.get_all(doctype, filters, fields)   # NO permission check
frappe.db.get_value(doctype, name, field)     # Single value, NO permission check
frappe.db.set_value(doctype, name, field, val) # Direct update, NO permission check or validation
frappe.db.exists(doctype, name)               # Check exists
frappe.db.count(doctype, filters)             # Count records
```

### Controller Hooks
```
Insert:  before_insert → autoname → validate → before_save → [DB INSERT] → after_insert → on_update
Save:    validate → before_save → [DB UPDATE] → on_update
Submit:  validate → before_submit → [DB UPDATE] → on_update → on_submit
Cancel:  before_cancel → [DB UPDATE] → on_cancel
```

### REST API
```
GET    /api/resource/{doctype}           # List
GET    /api/resource/{doctype}/{name}    # Read
POST   /api/resource/{doctype}           # Create
PUT    /api/resource/{doctype}/{name}    # Update
DELETE /api/resource/{doctype}/{name}    # Delete
POST   /api/method/{dotted.path}         # Custom method
```

### Form Scripts
```javascript
frappe.ui.form.on('DocType', {
    refresh(frm) { },
    validate(frm) { },
    fieldname(frm) { }  // Field change
});
```

## Read Full Documentation

**Start with:** `reference/frappe-framework-complete.md`

This file contains 20KB+ of comprehensive documentation covering all Frappe APIs with code examples.
