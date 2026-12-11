# Capstone Retrospective: From Week 1 Prompts to Shipped Production Systems

Dear Week 1 Bharathi,

When you started this track, you thought building with AI meant typing a single prompt, copying the generated snippet, and calling the feature done. Over the past eight weeks—across prompt engineering, retrieval and evaluation harnesses, accessible React state machines, interactive motion (`buttons-demo.html`), WebGL 3D (`3d-experience.html`), mobile debugging, peer critiques, and Lighthouse audits (`AUDIT.md`)—that mental model changed completely. The real work is never getting the first draft to render; it is engineering everything around the model so a real stranger on a phone or screen reader can trust it, use it, and verify it.

What changed most in how I work was shifting from **generation-first** to **verification-first**. Early on, I judged an interface by how clean it looked on my laptop screen. Then came real mobile checks on my phone, keyboard-only navigation passes, and peer critiques on my portfolio. Watching a clean desktop layout break on a narrow viewport, or seeing how a missing `aria-live` region leaves a screen-reader user silent during an async submission, forced me to treat edge cases as first-class requirements. Instead of hiding behind vague claims, I learned to ship live HTTPS URLs, write honest limitations lists, and back every claim with concrete numbers—whether that meant v2 evaluation pass rates or achieving a **99/100 Performance** and **100/100 Accessibility** Lighthouse mobile score.

### Three Most Transferable Lessons
1. **Transparency and Honest Limitations Build More Credibility Than Perfection:** Naming what AI generated, what I verified myself, and where a system still has boundaries (such as static `mailto:` form fallbacks or CDN runtime dependencies) turns a student project into credible engineering work.
2. **Design for the Constrained Environment First:** Mobile viewports, slow 4G networks, `prefers-reduced-motion` fallbacks, and keyboard-only traversal catch structural flaws early. When an interface works cleanly at 360px width with `44px` touch targets, zero layout shift, and accessible labels, desktop polish follows naturally.
3. **Treat AI Outputs as Untrusted Components Until Tested:** Whether evaluating an LLM workflow with structured rubrics or testing async UI states (`loading`, `streaming`, `error`, `success`), deterministic guardrails, clear state transitions, and automated Vitest/Playwright checks are what turn probabilistic AI into reliable software.

### What I Would Build Next
Next, I plan to connect my live portfolio and interactive demos to a lightweight FastAPI backend with real server-side telemetry logging and automated GitHub Actions CI checks on every pull request—so visitors can run live ATS resume-scoring and edge-IoT charging simulations directly inside the portfolio with persistent session history.

You started Week 1 wondering whether you could ship real, end-to-end AI products while still in college. Looking at the live links, audit reports, and working demos now deployed in this repository, you have your answer.
