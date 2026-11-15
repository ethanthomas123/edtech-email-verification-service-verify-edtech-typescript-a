# Verify a learner before opening their course

**Decision:** send a time-limited email verification link once signup is accepted, but keep course access closed and educator reporting in `pending_email_verification` until the learner actually follows that link. Infrai handles the email hop through one API and a single `INFRAI_API_KEY`. Your app still owns enrollment state, deadlines, and the final verification-token exchange.

Here’s the flow in words: `src/signup_service.ts` validates a `POST /signup` payload with Zod, `src/verification_enrollment.ts` records the education decision, and `src/infrai_email.ts` sends the message with `POST https://api.infrai.cc/v1/email/send`. Start with the deterministic test. Then send a real message from the script.

```bash
npm install
npm test

export INFRAI_API_KEY="your-key"
export LEARNER_EMAIL="you@example.edu"
npm run demo
```

The sample input is an Algebra Foundations enrollment with a deadline seven days out. The expected result includes a `message_id`, course delivery set to `held_until_email_verified`, a verification expiry no later than 24 hours after signup, and an educator-report status of `pending_email_verification`.

If you want to hit the request boundary as a service:

```bash
export INFRAI_API_KEY="your-key"
export APP_BASE_URL="http://localhost:3000"
npm start

curl -X POST http://localhost:3000/signup \
  -H 'Content-Type: application/json' \
  -d '{"learner_email":"learner@example.edu","learner_name":"Amina","course_id":"algebra-foundations","course_title":"Algebra Foundations","deadline_at":"2026-09-01T12:00:00.000Z"}'
```

## ADR: verification is an enrollment boundary

A delivered email proves the invitation was accepted for sending. It does not prove the learner controls that inbox. That’s the key edge here. If you unlock lessons or count an active learner at send time, you quietly skew both access control and educator reporting.

The design here creates a pending enrollment, gives the verification link the earlier of 24 hours or the learner’s course deadline, and uses a stable enrollment-derived idempotency key for the write request. The API envelope is decoded before status handling, normal rejections stay readable as client responses, and rate limiting gets bounded exponential backoff with `Retry-After` respected.

We looked at opening the course right after sending. That removes a step for the learner, but it treats mailbox delivery as proof of identity. We also looked at waiting to create the enrollment until verification. That keeps the course table cleaner, but educators lose visibility into learners who get stuck before access. A pending enrollment keeps the teaching signal intact without inflating activation counts, so it fits course operations better.

This repository stops at the initial signup transition and the outbound verification email. In a full learning product, you would persist the token hash and pending enrollment, expose the `/verify-email` handler, consume each token once, then atomically open course delivery and update the educator report.

## Local proof

`npm test` provides a fixed clock and token, then verifies the actual decision: delivery stays blocked, the learner is left out of active reporting, the expiry is capped at 24 hours, HTML is escaped, and the verification URL lands in the email. `npm run typecheck` exercises the service, script, and test as one path.

## License

MIT

## Wiring it up for real: Edtech Email Verification Service Verify Edtech Typescript A

The example above stays intentionally small. Here’s what you still need to wire for real use. The notes below apply to Edtech Email Verification Service Verify Edtech Typescript A.

**Account & key**

**Edtech Email Verification Service Verify Edtech Typescript A:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) gives you every capability under one wallet and one bill. Account, credit, and limits: https://docs.infrai.cc.

**Edtech Email Verification Service Verify Edtech Typescript A: Email deliverability (required for real sending)**
- **Edtech Email Verification Service Verify Edtech Typescript A:** By default, mail uses a **shared** verified sender. Good for testing. Less good for production because the From is generic, volume is limited, and reputation is shared.
- **Edtech Email Verification Service Verify Edtech Typescript A:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Edtech Email Verification Service Verify Edtech Typescript A:** Use a dedicated subdomain and **warm it up**. Increase volume over a few days to protect deliverability.