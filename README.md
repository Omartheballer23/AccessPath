# AccessPath — student job explorer
Independent concept for a Handshake student feature. Prototype with made-up data. Not affiliated with Handshake.

## Problem and scope
Students can find jobs by common filters, but may not know how accessible the interview process is until they contact the recruiter. AccessPath puts employer-provided interview details in the job view, with optional private preferences and a structured question workflow.

### Discovery (public documentation review, not personal account testing)
- Search and location filters already exist; another generic search overhaul duplicates functionality.
- Saving jobs/searches and alerts already exist; a basic shortlist would have less novelty.
- Interview accessibility: public job-search documentation did not identify a structured accessibility preference/filter or pre-application access card. This is a hypothesis, not proof of absence. The student should verify against their actual account before submission.
- Chosen because accessible interview information can reduce the uncertainty and extra communication burden for students, particularly Deaf and hard-of-hearing students.
- Sources: [Searching for jobs](https://support.joinhandshake.com/hc/en-us/articles/218693408-Searching-for-Jobs-and-Internships), [Saving job searches](https://support.joinhandshake.com/hc/en-us/articles/218693388-Saving-Job-Searches-and-Receiving-Job-Alerts), [Job filters](https://support.joinhandshake.com/hc/en-us/articles/360000641047-How-to-Help-Students-Filter-for-Jobs).
- A signed-in account walkthrough and screenshot side-by-side comparison are still to be completed by the student. This demo has an original visual identity rather than an exact recreation of Handshake.

## Live demo
https://accesspath-student-jobs.o-alzen23.chatgpt.site

## Run locally
No dependencies, keys, accounts, or backend required. Open index.html directly, or run:
```bash
python -m http.server 8000
```
Visit http://localhost:8000. To host on GitHub Pages without build tools, publish the repository root on the main branch.

## Try the flow
1. Choose Access preferences; select Live captions and ASL interpreter, then save.
2. Choose Matches my preferences in Interview access; Orbitworks Studio remains.
3. Save the job and view Saved.
4. Click Ask recruiter a question, review/edit the message, and send the simulated question.
5. My requests shows the fictional student and recruiter reply.
6. Clear filters or search for a non-existing role to see the empty state.

## Engineering choices
Plain HTML, CSS, and JavaScript; fictional structured job objects share a single options list. A single session-only state object drives filtering, job selection, saved roles, and messages. This avoids a database and prevents the demo from retaining accessibility preferences after refresh. Input is escaped when displaying messages. The browser does not send messages or connect to real services.
Unknown information is shown as Not provided, not as unavailable. Matching requires ALL explicitly selected preferences. Students can still browse every job; no employer eligibility score is assigned. All preferences are optional. The application button clearly indicates that application submission is outside the prototype scope.

## AI collaboration
ChatGPT was used for ideation, documentation review, UI implementation, code, and desktop flow testing. Agent rules: use fictional data, do not access or copy personal student profiles, do not contact real employers, distinguish simulated information from verified information, make small scoped changes, review code and test interactions, and disclose limitations.
One AI decision changed: instead of marking missing accessibility information as a negative eligibility signal, the UI uses Not provided and offers a question. Missing information should not imply an option is unavailable.
Student review required: validate the problem from firsthand usage and explain the choice in their own words.

## Assumptions
Employer-provided interview options would be structured and current in a real implementation. The fictional automatic reply is deterministic and only demonstrates the interaction. All names, employers, role details, compensation and messages are fictional. The preference and message state resets on reload. No actual applications or requests are sent.
The responsive layout uses CSS breakpoints, semantic labels, visible focus indicators, and visual status messages. Not formally audited for accessibility conformance.

## Validation
Desktop browser preview: preference selection, exact preference filtering, saving and opening saved jobs, recruiter message and reply, text search empty state, clearing filters; checked visually. The redesigned version was retested in desktop light and dark themes. JavaScript syntax check: passed. Mobile responsive CSS implemented, but real mobile device test not completed. Anonymous/incognito verification is still needed.
To measure improvement: compare completion time, number of steps to find interview access information, and percentage of students who can correctly distinguish unlisted vs unavailable support. Collect optional anonymous feedback without collecting disability diagnoses.

## Suggested submission (under 500 characters)
Students may not know whether an interview will support captions, ASL interpreters or written communication until they contact a recruiter. I chose interview access over another search filter or saved-jobs feature because it removes a barrier before applying. AccessPath adds private preferences, clear support details and a simulated recruiter question. Demo: https://accesspath-student-jobs.o-alzen23.chatgpt.site

## Version 2 — visual design
Original indigo and violet visual theme with lime primary preference action, clearer typography, responsive job cards and a light/dark theme switch. Only the theme choice is stored locally; no access preferences, requests or job saves persist after refreshing.
