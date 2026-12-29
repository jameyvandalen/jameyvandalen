<a href="https://github.com/jameyvandalen/nofreeride"><img src="./assets/tram.gif" width="100%" alt="Pixel art loop of an Amsterdam tram stop at night. A ticket inspector rejects a passenger with a 0.01 euro ticket and one with a cardboard sign saying ?paid=true, tells a third whose payment is pending to wait, and lets a paying passenger board tram 402, No Free Ride."></a>

# Jamey van Dalen

**I build web apps, and I look for ways to break them.**

I'm a Cybersecurity BSc student at the University of Applied Sciences Amsterdam, focused on offensive security and web application testing. I'm working toward red teaming and adversary simulation. Before going deep into testing, I built the kind of systems I now look for bugs in.

**Open to:** part-time or working student roles in security or full-stack development, and conversations about 3rd-year internships (2027) or junior roles.

<a href="https://www.linkedin.com/in/jameyvandalen/"><img src="./assets/linkedin.svg" height="39" alt="Jamey van Dalen on LinkedIn"></a>

### Can you spot the free ride?

One example of the kind of bug I like to find. This webhook verifies its signature, but it can still give credits away for free.

```ts
const event = stripe.webhooks.constructEvent(body, signature, secret);

if (event.type === "checkout.session.completed") {
  const session = event.data.object;
  await grantCredits(session.metadata.userId, 100);
}
```

<details>
<summary><b>There are two bugs. Click for the answer.</b></summary>

<br>

<img src="./assets/scan-revealed.svg" width="100%" alt="Terminal output of npx nofreeride on this webhook. High: Stripe webhook increments credits or inserts rows without dedup key. Critical: Checkout fulfillment does not check payment_status.">

<br>

1. **No deduplication.** Stripe can deliver the same event more than once, and each delivery grants another 100 credits.
2. **Completed doesn't mean paid.** With delayed methods such as SEPA Direct Debit, this event can fire while `payment_status` is still `unpaid`. If the debit fails later, the user already has the credits.

</details>

### Projects

- **[nofreeride](https://github.com/jameyvandalen/nofreeride)** is the ticket inspector from the tram, as a local static checker. It scans Next.js, Stripe, Supabase and AI SDK apps for bugs that let users get paid plans or API credits for free: `npx nofreeride`
- **Client pentest**, in progress as part of my degree: a white-box and black-box web app test following OWASP methodology, under NDA.
- **Headless webshop**, built solo with React, WooCommerce and a custom PHP middleware layer for caching, rate limiting, CSRF protection and payment flows.

### Tools

- **Web testing:** Burp Suite, Nuclei, ffuf, Nmap, Semgrep
- **Analysis:** Wireshark, Procmon, IDA
- **Building:** TypeScript, JavaScript, PHP, Python, C/C++, Docker, Linux
- **Practice:** HackTheBox, CTFs, OWASP web app testing
