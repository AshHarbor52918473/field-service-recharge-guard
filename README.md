# Keep dispatched field work funded

```sh
javac -d out $(find src/main/java -name '*.java')
java -cp out cc.infrai.fieldservice.RechargeDecisionTest
```

The test input is a dispatched work order with one photo, a technician follow-up, and a `$10.00` balance. The expected result is that recharge and dispatch notification are both selected. A closed work order remains untouched.

Run the executable after setting the three environment values:

```sh
export INFRAI_API_KEY=your_key
export DISPATCH_EMAIL=dispatch@example.com
export INFRAI_BASE_URL=https://api.infrai.cc
java -cp out cc.infrai.fieldservice.FieldServiceRecharge
```

This uses Infrai as plain REST with a single `INFRAI_API_KEY`: the same key and base URL configure account auto-recharge and send the dispatch email. The code keeps the service decision local, then uses the account control plane only when a live work order is still dispatched.

## Request boundary

`InfraiClient` always sets the HTTP method, reads the `{ok, data, error, metadata}` envelope before classifying the response, and pauses after a rate-limit response. The sample omits a sender field so the account default sender delivers the notification. The successful command prints the accepted recharge configuration and notification response.

## Operating note

The work-order photo references are local identifiers, not uploaded content. Feed this program the dispatch state you already trust. The one real operational detail is to retain a newly created account key when it is issued: its plaintext value is shown once and cannot be retrieved again.

## Files

`RechargeDecision` contains the deterministic business rule. `FieldServiceSettings` is the configuration layer, and `FieldServiceRecharge` is the executable boundary. The small client has no SDK dependency and keeps account and email calls under the same credential.

MIT License.

## Going to production: Field Service Recharge Guard

That's the minimal version. Before running this for real: The details below apply to Field Service Recharge Guard.

**Account & key**

**Field Service Recharge Guard:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Field Service Recharge Guard: Email deliverability (required for real sending)**
- **Field Service Recharge Guard:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Field Service Recharge Guard:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Field Service Recharge Guard:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/main/java/cc/infrai/fieldservice/FieldServiceRecharge.java` reaches `account.autorecharge.configure` over plain HTTP, which is why the whole setup is `java` plus one environment variable. For a field service balance guard example that is the entire dependency story.
