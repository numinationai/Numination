# Numination backend contract

The Flutter client is intentionally decoupled from the Next.js/Prisma backend. Keep the backend in its own private repository.

Authenticated HTTP requests use:

`Authorization: Bearer <Supabase access token>`

Configured base URL:

`API_BASE_URL=https://whxqciwphwgzcshejpty.supabase.co/functions/v1/api`

## Routes carried over from the supplied Kotlin client

`GET /projects`
`POST /projects`
`GET /projects/:projectId/files`
`POST /projects/:projectId/files`
`PUT /projects/:projectId/files/:fileId`
`DELETE /projects/:projectId/files/:fileId`
`POST /ai/chat`
`POST /ai/agent/execute`
`GET /credits`
`GET /credits/history`
`POST /credits/recharge`
`GET /memory`
`POST /memory`
`GET /notifications`
`POST /notifications` with `mark_all_read` or `mark_read` + `id`
`GET /activity`
`GET /owner?view=stats`
`GET /owner?view=users`
`GET /owner?view=audit-logs`
`GET /owner?view=pending-recharges`
`POST /owner` for `approve`, `reject`, and `adjust-credits`
`GET /auth/me`
`GET /meta/app-version`

## Numination subscriptions and billing

`GET /payments/plans`
`POST /payments/paypal/create-subscription` with `{ "packageId": "pro_2027_monthly | max_2027_monthly | business_2027_monthly" }`
`GET /payments/subscription`
`POST /payments/paypal/cancel-subscription`
`GET /payments/history`
`GET /payments/status?paymentId=:paymentId`

Monthly Pro, Max, and Business plans use PayPal recurring subscriptions. They are not activated when the approval page opens: the server activates access and grants the period credits only after a signed PayPal payment webhook is verified. The client must display the provider-confirmed subscription state. The older one-time PayPal order route is not used for monthly subscriptions.

The private backend deployment requires provider-created PayPal plan IDs in server environment variables:
- `PAYPAL_WEBHOOK_ID` for the signed PayPal webhook
- `PAYPAL_PLAN_ID_PRO`
- `PAYPAL_PLAN_ID_MAX`
- `PAYPAL_PLAN_ID_BUSINESS`

The API reports recurring PayPal as unavailable until the webhook ID, all three plan IDs, and the PayPal API credentials are configured. Do not put provider credentials or plan-management secrets in the Flutter app.

## Shared chats

`POST /shared-chats/assistant/queue` receives `prompt`, `sharedChatId`, and the exact `messageId` that contains `@numination`. The server verifies that the invoking user belongs to the group and that the message belongs to that user. Business entitlement is checked on the group owner; invited members do not need their own Business subscription. The AI response is stored as a group message by the backend worker.
