# End-to-End Quickstart

1. **Discover & Recommend Themes (`search_catalog` / `recommend_designs`)**
   Query live themes without authentication to present thumbnails and design descriptions to the user.
2. **Stage Customer Photos (`upload_customer_photos`)**
   Pass public HTTPS image URLs (`photo_urls`), encoded photo objects (`photos`), or `mode: "session"` to obtain verified `agent-...` `photoToken` references. Raw arbitrary external URLs are rejected during checkout.
3. **Check Complimentary Eligibility (`check_complimentary_eligibility`)**
   Verify whether the sender email qualifies for a complimentary (`$0`) first card under the global one-per-customer rule.
4. **Create Checkout or Complimentary Order (`create_checkout_session`)**
   Pass `theme`, `sender`, `recipient`, `personalization`, `photos` (verified `photoToken`s), and `payment.method` (`"complimentary_first_card"` or `"hosted_checkout"`).
5. **Retrieve Shareable Playback (`get_order_status`)**
   Poll `get_order_status(order_id)` for final delivery status and the recipient theater `playbackUrl`.
