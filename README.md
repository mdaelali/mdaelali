### Hi, I'm Ali Hasanli 👋

CS student from Azerbaijan. I build software I'd actually use myself, ship it to real users, and keep it running.

🌐 [alihasanli.com](https://alihasanli.com) · 🎯 [myfocusai.app](https://myfocusai.app) · 📫 [alihasanli1905@gmail.com](mailto:alihasanli1905@gmail.com)

---

## Projects

<table>
<tr>
<td width="50%" valign="top">

### 🎯 FocusAI
**Live: [myfocusai.app](https://myfocusai.app)** · [Repository](https://github.com/mdaelali/focusai)

A privacy-first attention companion for online lessons. Students open it beside Zoom, Meet or Teams; their webcam is analysed **on their own device** and the teacher sees only a word: *attentive*, *taking notes*, *stepped away*. Video never leaves the student's computer.

- On-device computer vision: MediaPipe Face Landmarker (478 landmarks, head pose, gaze), EfficientDet for phone detection, a lighting probe for screen glow, all in WebAssembly
- Behaviour layer that treats normal life as normal: writing notes, picking something up, or a parent walking in never alerts anyone
- Live host dashboard: class attention bar, minute-by-minute chart, toasts, tones and desktop notifications, suggested check-ins
- Lesson presets with permanent room codes; per-student episode review and JSON/CSV reports
- Keeps analysing in a background tab (a Web Worker drives the loop when frames stall)
- 16 scenario tests, strict CSP, MIT licensed

`TypeScript` `React 19` `Vite` `Tailwind 4` `MediaPipe` `Supabase Realtime` `Vercel`

[![FocusAI host dashboard](https://raw.githubusercontent.com/mdaelali/focusai/main/docs/screenshots/host.png)](https://myfocusai.app)

</td>
<td width="50%" valign="top">

### 📚 Resource Hub
**Live: [alihasanli.com](https://alihasanli.com)** · [Repository](https://github.com/mdaelali/technical-resource-hub)

A focused study workspace for CS students. Clear documentation cards, a real online compiler, timed mock exams, and progress that follows you across devices.

- Documentation across Algorithms, Logic Problems and Exam Prep, with "mark mastered" tracking
- Online compiler for **Java, Python and C++** via Judge0, with a resizable split editor
- AP CSA-style mock exams with MCQ and FRQ, attempts and best scores saved to your account
- Daily learning plan that resets at local midnight, automatic study streak, a competitive Code Sprint mode
- Supabase auth with email flows, row-level security, device-to-cloud state merging so progress is never lost
- Lighthouse 99 / 98 / 100 / 100

`JavaScript` `React 19` `Vite` `Tailwind` `Supabase` `Judge0` `Resend` `Vercel`

[![Resource Hub dashboard](https://raw.githubusercontent.com/mdaelali/technical-resource-hub/main/docs/screenshots/dashboard.png)](https://alihasanli.com)

</td>
</tr>
</table>

---

## How I think about software

- **Specific beats abstract.** A real bug fixed teaches more than another generic feature.
- **Less, but better.** I cut features before adding new ones.
- **The user is the spec.** If the first 30 seconds aren't obvious, the design is wrong.
- **Privacy is a feature.** FocusAI exists because the obvious design, uploading student video, is the wrong one.
- **Verify, don't hope.** Scenario tests, scripted browser runs, and checks against the live site before every push.

## Stack

**Most:** React · TypeScript · Vite · Tailwind · Supabase · Java · Python · C++
**Also:** MediaPipe / on-device ML in the browser · Playwright · Vercel · Cloudflare DNS
**Learning right now:** realtime systems, row-level security and auth flows, performance on weak devices, computer vision that respects people

## Reach me

📫 [alihasanli1905@gmail.com](mailto:alihasanli1905@gmail.com) · 🌐 [alihasanli.com](https://alihasanli.com) · 🎯 [myfocusai.app](https://myfocusai.app)
