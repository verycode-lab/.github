<div align="center">
  <br>
  <a href="https://verycode.org">
    <img src="https://cdn.nearcord.com/brand/verycode-lab/verycode-emblem-transparent-160.png" alt="Verycode Lab" width="76" height="76">
  </a>
  <h1>Verycode Lab</h1>
  <p>
    Independent software engineering studio based in Nice, France.<br>
    Building <strong><a href="https://nearcord.com">Nearcord</a></strong> &mdash; end-to-end encrypted companion SDKs and native applications.
  </p>
  <p>
    <a href="https://verycode.org"><strong>verycode.org</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://nearcord.com"><strong>nearcord.com</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://nearcord.com/docs">Docs</a>
    &nbsp;&middot;&nbsp;
    <a href="https://nearcord.com/verification">Protocol Verification</a>
    &nbsp;&middot;&nbsp;
    <a href="mailto:support@verycode.org">Contact</a>
  </p>
  <br>
</div>

---

### Nearcord

Nearcord connects mobile, TV, and web applications directly to the user's own desktop Codex runtime &mdash; over local Wi-Fi (LAN) or our blind end-to-end encrypted Relay v2 (`wss://relay.nearcord.com/v2/client`).

- **Hybrid post-quantum E2EE:** `X25519 + ML-KEM-768` (FIPS 203), dual `Ed25519 + ML-DSA-65` authentication, and `ChaCha20-Poly1305` framing inside a shared Rust protocol core.
- **Formally modelled in Tamarin:** 98 verified all-traces security lemmas across 25 protocol configurations, 135 NIST test vectors (80 ML-KEM-768 + 55 ML-DSA-65), and 19/19 crash-safe token rotation boundaries ([read the verification overview](https://nearcord.com/verification)).
- **3-level desktop permissions:** `chat` (read-only sandbox), `workspace` (isolated per-thread directory), and `full_agent` (transparent Codex events and approvals with 6-digit SAS verification).

---

### Official SDKs & Distribution

All public SDK sources live in **[`verycode-lab/nearcord-sdk`](https://github.com/verycode-lab/nearcord-sdk)**.

| Platform | Package / Artifact | Source | Status |
|---|---|---|---|
| **TypeScript / Web / Node 22+ / Bun** | `npm install @nearcord/sdk` | [`js/`](https://github.com/verycode-lab/nearcord-sdk/tree/main/js) | Available on npm |
| **Android & Android TV (Kotlin, API 26+)** | `com.nearcord:sdk:0.1.0` (`https://cdn.nearcord.com/maven`) | [`android/`](https://github.com/verycode-lab/nearcord-sdk/tree/main/android) | Available on CDN Maven |
| **iOS & macOS (Swift 6, iOS 16+ / macOS 13+)** | `NearcordSDK` (`NearcordProto.xcframework`) | &mdash; | Coming soon |
| **Desktop & Consumer Apps** | `Nearcord.app`, Live Translate, Nearcord TV, Kids TV, Signage | &mdash; | Coming soon |

```ts
import { NearcordClient } from '@nearcord/sdk';

const client = new NearcordClient({
  appId: 'com.studio.web',
  appName: 'Studio Web',
  relayUrl: 'wss://relay.nearcord.com/v2/client',
});

const session =
  (await client.restoreSession()) ??
  (await client.pairByCode('482-917-305', {
    access: 'chat',
    onSasCode: (sas) => console.log('Confirm SAS on desktop:', sas),
  }));

const thread = await session.createThread({ title: 'First chat' });
const turn = thread.send({ text: 'Hello from Nearcord', events: true });
for await (const event of turn.events) {
  if (event.type === 'delta') process.stdout.write(event.text);
}
```

---

### For AI Coding Agents

Give Claude Code, Codex, Antigravity, or Cursor clean machine-readable specs with zero HTML noise:

- **Index:** [`https://nearcord.com/llms.txt`](https://nearcord.com/llms.txt)
- **Complete single-fetch reference:** [`https://nearcord.com/llms-full.txt`](https://nearcord.com/llms-full.txt)
- **Integration skill (`SKILL.md`):** [`https://nearcord.com/skill.md`](https://nearcord.com/skill.md)

---

<div align="center">
  <sub>
    <strong>Verycode Lab, SAS</strong> &middot; Nice, France &middot;
    <a href="https://verycode.org/products/">Products</a> &middot;
    <a href="https://nearcord.com/privacy">Privacy</a> &middot;
    <a href="https://nearcord.com/terms">Terms</a> &middot;
    <a href="mailto:support@verycode.org">support@verycode.org</a>
  </sub>
</div>
