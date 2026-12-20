# MCP Security & Governance — Operator Checklist

**Month 1 contribution · AAIF Ambassador portfolio (January 2027 intake)**
By [Xin-Kuan Yeh](https://www.linkedin.com/in/xinkuan) ·
Portfolio: https://leoyehai.github.io/

Most MCP demos show how to connect a model to tools. Production asks a
harder question: **who is allowed to make which tool do what, and can you
prove it afterwards?** This checklist is the operator's version — eleven
security boundaries, a five-point token check, and an audit evidence chain.
Use it before an MCP server touches real data or real change.

> Rule of thumb: every boundary validates for itself. Never inherit trust
> from the previous hop.

## The eleven boundaries

### 1. Trace & timeout — a timeout is not a failure proof
- [ ] Every request carries a trace/correlation ID end to end
- [ ] On timeout, state is **unknown**, not "failed": check the downstream
      system before retrying a mutating call
- [ ] Retries of mutations require idempotency keys

### 2. Untrusted content — tool output is data, not instructions
- [ ] Treat tool results, retrieved documents, and web content as untrusted
- [ ] Indirect prompt injection in tool output must not escalate privileges
- [ ] The model proposes; policy decides

### 3. No token passthrough
- [ ] Never forward a client's token to a downstream API
- [ ] The MCP server uses its **own** credential for downstream systems,
      scoped to what the tool needs
- [ ] A token minted for one audience is rejected by every other audience

### 4. Server-side secrets
- [ ] Downstream API keys are configured securely **on the server**
- [ ] Secrets never travel in tool arguments, URLs, or model context
- [ ] TLS and log scrubbing are not secret management

### 5. OAuth issuer validation — mix-up defense
- [ ] Validate `iss` on every token; pin the expected issuer per server
- [ ] Authorization responses are bound to the server that requested them
- [ ] Discovery metadata is fetched over HTTPS and cached with care

### 6. Audience binding
- [ ] Every token is checked for `aud` matching this MCP server
- [ ] Resource indicators are used when requesting tokens
- [ ] A valid token for another service is an invalid token here

### 7. SSRF & redirects
- [ ] Outbound URLs from tools are allowlisted by scheme and host
- [ ] Redirects are re-validated, including DNS rebinding checks
- [ ] Cloud metadata endpoints are unreachable from tool execution

### 8. Audit attribution
- [ ] Every call is attributable to a person or workload identity — no
      shared service identity hiding who acted
- [ ] Audit records capture who, what tool, when, and outcome
- [ ] Arguments containing secrets are rejected, and audit logs never store
      raw arguments

### 9. Least-privilege scopes & just-in-time authorization
- [ ] Scopes are per-tool and read/write separated; viewers get read-only
      allowlists
- [ ] Elevation is just-in-time, short-lived, and revocable
- [ ] Standing broad access ("admin token for the agent") is a finding

### 10. Elicitation — form mode vs URL mode
- [ ] Sensitive input (credentials, payment) uses URL-mode elicitation to a
      trusted page, never form fields through the model
- [ ] The user sees exactly which server is asking, and why
- [ ] Consent is explicit per action, not blanket

### 11. Bind every authority
- [ ] Identity, scope, audience, and consent are checked together on each
      call — not once at connect time
- [ ] Session state cannot widen authority granted at authorization time
- [ ] Local proxies and gateways enforce the same policy as the server

## Token five-check

Before accepting any token, verify all five:

1. **Issuer** — issued by the expected authorization server (`iss`)
2. **Audience** — minted for this MCP server (`aud`)
3. **Expiry** — `exp`/`nbf` within clock-skew tolerance
4. **Scope** — covers this tool and this operation, nothing more
5. **Binding** — presenter is the subject the token was issued to

## Audit evidence chain

- [ ] Append-only audit log; entries hash-chained so tampering is evident
- [ ] Each entry links trace ID → identity → tool → policy decision →
      outcome
- [ ] Retention and export defined before go-live, not after an incident
- [ ] Honest status: if your audit is a plain database table today, say so —
      "not yet chained" is a roadmap item, not a failure to hide

## Operator go / no-go

Ship to production only when you can answer, with evidence:

- Who can call this tool, with what scope, approved by whom?
- What happens on timeout, injection, and token replay?
- Where do secrets live, and who can read them?
- Can you reconstruct last Tuesday's calls, attributed to people?

If any answer is "we'll add it later," keep the server in evaluation —
label it honestly, and iterate. That honesty is what makes agentic systems
operable.

---

*Part of a monthly, project-based contribution series for the
[AAIF Ambassador Program](https://aaif.io/learn-more-about-the-program).
Next: agentgateway policy & audit-trail walkthrough.*
