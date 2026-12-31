<img src="./assets/horizon.png" width="100%" alt="Prashlesh Pratap Singh — Software engineering and applied ML" />

<p align="center"><samp><a href="https://www.linkedin.com/in/prashlesh/">LinkedIn</a> · <a href="https://x.com/_prashlesh">X</a> · <a href="https://instagram.com/prashlesh_8055">Instagram</a></samp></p>

**Hey, I'm Prashlesh.** I started freelancing in 2024, the same year I started computer science at Woxsen University. One of my jobs was building a raffle system for product drops. People could enter in real time, and the store could pick a winner.

### Selected engineering work

- **[Most Valuable · Next.js and TypeScript](https://github.com/PrashleshPratapSingh/most-valuable/commit/87c953ff6f6d703518b0fa07d0582eece998cb18)** — A shopper buying a shirt could get a “No active raffle” error. I followed the selected size and colour from the cart to checkout, corrected how direct purchases were classified and separated Stripe errors from order storage errors.
- **[Fathom · Python and PostgreSQL](https://github.com/PrashleshPratapSingh/Fathom/commit/24cbff5f93fcec57a406af1a7d4336a6427921fd)** — I built the trace ingestion API, schema and Python SDK for our team. Each step records its parent so a developer can follow an agent’s nested calls.
- **[OpenSSF · four merged changes](https://github.com/ossf/cve-bin-tool/pulls?q=is%3Apr+is%3Amerged+author%3APrashleshPratapSingh)** and **[Django REST framework · merged documentation fix](https://github.com/encode/django-rest-framework/pull/10166)**

### Applied machine learning

These days I'm fascinated by a different kind of pick. **How soon can you tell which movie to recommend?**

#### Try the problem my team took to Technoverse

Imagine I'm picking a movie for you tonight. I can ask about five films you've seen. Each like adds points, each dislike subtracts them. If the score finishes above zero, I'll recommend tonight's pick.

You liked the first two. **Do I need to ask about the other three?**

<img src="./assets/films.png" width="100%" alt="Five film tickets. Two likes give +3 and +2. The remaining answers are worth plus or minus 2, 1 and 1." />

<details>
<summary><strong>Reveal the answer</strong></summary>

No. You're at **+5**. Even if you hated all three, the score would drop by just 4. The recommendation is locked in. Whether you'll actually enjoy the movie is a different question.

</details>

That's the idea behind [**LastAsk**](https://github.com/AdarshJ173/lastask), our **first-place project at Technoverse 2026**. In simulations on MovieLens 1M, we asked **2.81 questions out of 16** on average and always reached the same decision as the model with all 16 answers.

### Three things I've learned by building

**An old name can hide a security issue.** When I added aria2 detection to [OpenSSF's CVE Binary Tool](https://github.com/ossf/cve-bin-tool/pull/6468), a reviewer pointed out that older vulnerabilities were filed under the author's name. I added both names so the scanner could find those records too.

**89% accuracy can hide 12 missed attacks.** My [LLM Guardian classifier](https://github.com/PrashleshPratapSingh/LLM_Guardian_V2-/tree/feat/explainable-evaluation#classifier-evaluation) got 98 of 110 prompts right. Every mistake was an attack it let through. Now the first number I look at is how many attacks it caught — 29 of 41.

**A faster answer is only useful if it's still right.** I built [Vecopt](https://github.com/PrashleshPratapSingh/Vecopt) to catch subtle changes in AI-optimized Python, like a shuffled row or a missing value, before timing it.

<details>
<summary><strong>More work · WoxHack, Fathom &amp; Django REST framework</strong></summary>

- [RitzRL-SQD](https://github.com/AdarshJ173/ritzrl-sqd) — Our team won **WoxHack 2026**. We tested quantum chemistry methods against exact energy calculations at 14 nitrogen bond lengths.
- [Fathom](https://github.com/PrashleshPratapSingh/Fathom) — Trace an AI agent's decisions and replay one branch while leaving the others intact.
- [Django REST framework](https://github.com/encode/django-rest-framework/pull/10166) — I fixed a documentation example that showed how to create and update records in one request.

</details>

---

**I'm looking for a remote software engineering internship.** I can work part-time during the semester or full-time for two to three months. [Tell me what you're building ↗](https://www.linkedin.com/in/prashlesh/)
