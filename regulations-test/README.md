# T&T Regulations Test Trainer

A static website for practising the Trinidad and Tobago driver's regulations
(written) test. Open `index.html` in any browser; no build step or server needed.

## What it covers

- **Private car & motorcycle (Class 1 & 3):** the 85 questions from the Ministry of Transport
  (Licensing) *Light Motor Vehicle Driver's Examination Study Guide*, checked against its official
  answer sheet. Question 71 has five options (a–e), as in the booklet.
- **Heavy & extra heavy vehicles (Class 4 & 5):** 62 questions from the TTRegs.com study guide.
- **Taxi (public service vehicle):** 62 questions from the TTRegs.com study guide.
- **65 road signs** (danger warning, regulatory, informative) and **6 hand signals**, shared by
  all three; they match the booklet's Highway Code pages and hand signals sheet.
- **Traffic light signals:** the booklet's Highway Code page on traffic lights, the green arrow,
  no right/left turn signal signs and the box intersection.

## Features

- Pick your test type, then practise by category or study the answers first.
- Questions and answer choices are shuffled every time you start a quiz, mock test or retry
  ("All of the above" stays last; questions whose choices refer to other choices by letter keep
  the booklet order). The study lists stay in booklet order.
- Each answer is marked right or wrong straight away, with the correct one shown.
- Mock test: 14 multiple choice, 12 road signs or traffic light signals, and 4 hand signals.
- Results show a pass/fail verdict against an adjustable pass mark (80% by default,
  an estimate; the Licensing Division does not publish the real figure online).
- "Review my mistakes" and per-category best scores, saved in the browser.

## Files

- `index.html` – the page, styles and quiz logic
- `data.js` – questions, answers, sign and traffic light images (embedded) and hand signals

The study guide content is included for personal study.
