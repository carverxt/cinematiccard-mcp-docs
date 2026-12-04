# Tool Reference (`com.cinematiccard/cinematiccard`)

All tools are exposed over JSON-RPC 2.0 via Streamable HTTP at `https://cinematiccard.com/api/ucp/mcp`.

- `search_catalog`: `{ query?, page?, page_size? }`
- `lookup_catalog`: `{ product_id }`
- `get_product_options`: `{ product_id, current_selections? }`
- `preview_cart`: `{ items?: [{ product_id, selections?, quantity? }], product_id? }`
- `recommend_designs`: `{ query?, occasion?, audience?, subcollection?, limit? }`
- `check_complimentary_eligibility`: `{ sender_email, test_run? }`
- `upload_customer_photos`: `{ mode?, photo_urls?, photos?: [{ base64, filename?, mime_type?, url? }] }`
- `create_checkout_session`: `{ product_id?, theme?, sender?, recipient?, personalization?, photos?, photo_tokens?, payment?, cart?, terms?, scheduled?, idempotency_key?, test_run?, abt_consumer_pubkey? }`
- `get_checkout`: `{ order_id }`
- `get_order_status`: `{ order_id }`
