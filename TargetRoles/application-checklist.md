# Application checklist

Reusable steps for the apply stage, after the `job-targeting` skill returns `Apply`. Trimmed from the PowerSchool application notes; nothing here is specific to one posting.

## Fit snapshot (write it before anything else)

- **Strengths to lead with:** the posting's must-haves that a specific resume bullet proves, in the posting's own terms.
- **Real gaps (address, don't hide):** name each one and decide your honest position before submitting. Don't claim a tool, service, or framework you haven't used, and say no more in the cover letter or messages than the resume bullets do.

## LLM / agentic gap (for postings that headline it)

- **If the Amdocs pipeline uses LLMs/agents at all** (LLM-assisted translation, test-gen, self-correction, prompt/agent orchestration): add ONE resume bullet under Amdocs and state it concretely in the cover letter's last paragraph. This flips the biggest gap into a match — do it only if it's true.
- **If it's fully deterministic:** frame the deterministic, compiler-grade conversion core as the *reliable foundation* that agentic self-correction rides on. Be ready to say in a screen: *"I've built the hard part — correct, testable conversion; wiring LLM orchestration on top is additive, and I've used AI coding tools daily."*

Do NOT list Semantic Kernel/LangChain (or any other framework) as a skill unless you've actually used it.

## Cover letter (four parts)

1. **Subject:** `[Title] (Req [id])`.
2. **Opening paragraph:** map the current Amdocs work onto the posting's core problem.
3. **Two things you'd bring:** each tied to one resume job (e.g. the Harvard compiler thesis; the Cimpress migration).
4. **Closing:** the honest framing of the main gap, one line asking to talk, then the name and contact line from the resume.

## LinkedIn outreach (do this within 24h of applying)

A referral or a hiring-manager reply moves the needle far more than the portal alone.

**Who to find (LinkedIn searches):**
- **Recruiter** (note any `#LI-…` tag in the posting): search `[Company]` + `Technical Recruiter` / `Talent Acquisition`.
- **Hiring manager:** `[Company]` + (`[team]` OR `[product]` OR `modernization`) + (`Director` OR `Sr Director` OR `VP` OR `Engineering Manager`).
- **A future peer (for a referral):** `[Company]` + the role's stack keywords. A current engineer's referral is the strongest single lever.

**Connection request (≤300 chars):**
> Hi [Name] — applying for the [Title] role on [Company]'s [team] ([the problem in a phrase]). I do this at Amdocs today: [one-line match]. Would love to connect and hear about the team.

**Recruiter / hiring-manager note (InMail):**
> Hi [Name], I just applied for the [Title] role (req [id]). [One sentence: the closest match between the current Amdocs work and the posting.] [One sentence: a second proof from the resume.] I'd love 15 minutes to hear about [something specific from the posting]. Thanks — George.

## Application field answers

- **Desired compensation:** a base range ending just under the top of the posted band, plus "open on total comp (bonus + equity)." Anchor near the top, but do NOT exceed the band or you risk an auto-screen.
- **Visa sponsorship needed?** No.
- **Authorized to work in the US?** Yes.
- **Location:** Remote (US); based in Needham, MA.
- **Resume:** attach the tailored PDF. Add your LinkedIn URL.

## Submission checklist

1. Build `BaseResume/GeorgeTatar.tex` with the flags that fit the role → PDF; confirm it's text-selectable (ATS-readable).
2. Decide the LLM framing (above); update the resume bullet + cover-letter closing if the LLM work is real.
3. Apply on the primary ATS; attach PDF + cover letter; complete screening questions.
4. Within 24h: send the 3 LinkedIn messages (recruiter, hiring manager, one peer).
5. Log the outcome in the posting's cluster file in this folder.

## If you get a screen — three things to have ready (modernization roles)

- A 60-second story of the Amdocs conversion work: input (COBOL), transform (parse → IR → C#), how you verify equivalence.
- Your honest take on GenAI in modernization: where LLMs help (translation, test-gen, self-correction) vs. where determinism must win (correctness, parity).
- One concrete "reading legacy behavior" example (Amdocs copybook→schema mapping, or the Akruto clean-room Exchange work).
