# ERPNext Integrations Module

The Integrations module provides connectivity with external services and platforms.

## Key Features

### Payment Gateways
- Stripe
- PayPal
- Razorpay
- Braintree
- GoCardless

### E-commerce Platforms
- Shopify
- WooCommerce
- Amazon
- Magento

### Communication
- Email (SMTP/IMAP)
- SMS providers
- Slack
- Google Calendar

### Accounting Services
- QuickBooks
- Tally
- Plaid

### Shipping
- Shiprocket
- Various couriers

### Other
- Google Maps
- OAuth 2.0
- LDAP authentication
- Webhooks

## Key DocTypes

| DocType | Description |
|---------|-------------|
| `Payment Gateway Account` | Payment gateway setup |
| `Connected App` | OAuth applications |
| `Webhook` | Outbound webhooks |
| `Social Login Key` | Social auth config |

The online store is a separate app, `webshop`, since v15.

## API Examples

### Configure Stripe
```python
doc = frappe.get_doc({
    "doctype": "Payment Gateway Account",
    "payment_gateway": "Stripe",
    "currency": "USD",
    "payment_account": "Bank Account - MC"
})
# Set API keys in payment gateway
```

### Create Webhook
```python
doc = frappe.get_doc({
    "doctype": "Webhook",
    "name": "Order Notification",
    "webhook_doctype": "Sales Order",
    "webhook_docevent": "on_submit",
    "request_url": "https://api.example.com/webhook",
    "request_method": "POST",
    "enable_security": 1,  # Signs each request so the receiver can verify it
    "webhook_secret": frappe.conf.get("order_webhook_secret")  # from site_config.json
})
doc.insert()
```

### Configure OAuth
```python
doc = frappe.get_doc({
    "doctype": "Connected App",
    "provider_name": "Google",
    "client_id": frappe.conf.get("google_client_id"),  # from site_config.json
    "client_secret": frappe.conf.get("google_client_secret"),  # from site_config.json
    "authorization_uri": "https://accounts.google.com/o/oauth2/auth",
    "token_uri": "https://oauth2.googleapis.com/token"
})
doc.insert()
```

## Webhook Configuration

Trigger webhooks on document events:

```python
{
    "doctype": "Webhook",
    "webhook_doctype": "Customer",
    "webhook_docevent": "after_insert",
    "request_url": "https://api.example.com/customers",
    "request_method": "POST",
    "enable_security": 1,
    "webhook_secret": frappe.conf.get("customer_webhook_secret"),  # from site_config.json
    "request_structure": "JSON",
    "webhook_json": "{ \"name\": \"{{ doc.name }}\", \"email\": \"{{ doc.email_id }}\" }"
}
```

Send only the fields the receiver needs, over HTTPS. Frappe puts the signature in the `X-Frappe-Webhook-Signature` header: a base64 HMAC-SHA256 of the request body.

### Receive a Webhook

A webhook endpoint has to allow guests, so the signature is what protects it. Verify it before reading the payload. Header names and formats differ by provider, so follow their documentation.

```python
import base64
import hashlib
import hmac

import frappe
from frappe.rate_limiter import rate_limit

@frappe.whitelist(allow_guest=True, methods=["POST"])
@rate_limit(limit=60, seconds=60)
def receive_order_webhook():
    secret = frappe.conf.get("inbound_order_webhook_secret")
    if not secret:
        frappe.throw("Webhook secret is not configured")

    body = frappe.request.get_data()
    digest = hmac.new(secret.encode(), body, hashlib.sha256).digest()
    expected = base64.b64encode(digest)
    received = (frappe.get_request_header("X-Webhook-Signature") or "").encode()

    if not hmac.compare_digest(expected, received):
        frappe.throw("Invalid signature", frappe.PermissionError)

    payload = frappe.parse_json(body.decode())
    # The job runs as Guest. Switch to a limited integration user inside it.
    # Record processed event IDs so that a repeated request is ignored.
    frappe.enqueue("my_app.webhooks.process_order", order_id=str(payload["id"]))
    return {"status": "accepted"}
```

## Integration Methods

### REST API
Standard REST endpoints for all DocTypes

### Data Import/Export
- CSV/Excel import
- Data export tools
- Scheduled backups

### Custom API Endpoints
```python
LEAD_FIELDS = ("lead_name", "company_name", "email_id")

@frappe.whitelist(methods=["POST"])
def create_lead_from_partner(data: dict):
    frappe.only_for("Partner Integration")  # A role you create for this integration

    values = {f: data[f] for f in LEAD_FIELDS if f in data}
    if not values.get("email_id"):
        frappe.throw("email_id is required")
    frappe.utils.validate_email_address(values["email_id"], throw=True)

    lead = frappe.get_doc({**values, "doctype": "Lead"})
    lead.insert()  # The role also needs create permission on Lead
    return {"name": lead.name}
```

## E-commerce Sync

### Shopify Integration
- Product sync
- Order import
- Inventory sync
- Customer sync

### WooCommerce
- Bidirectional sync
- Order processing
- Stock updates

## Payment Flow

1. Customer initiates payment
2. Redirect to payment gateway
3. Process payment
4. Callback to ERPNext
5. Update invoice status
6. Record payment entry

## Scheduled Sync

Use hooks for scheduled integration:
```python
# hooks.py
scheduler_events = {
    "hourly": [
        "myapp.integrations.sync_shopify_orders"
    ]
}
```

## Reports

- Payment Gateway Transaction Log
- Integration Sync Status
- Webhook Delivery Status
