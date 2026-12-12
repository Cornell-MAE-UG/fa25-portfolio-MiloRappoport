---
layout: project
title: "Engineering Ethics of the Boeing 737 MAX"
author: "Milo Rappoport"
course: "MAE 4300: Engineers and Society (Cornell University)"
date: 2026-12-11
image: /assets/images/image.jpg
---



## Background

Engineers almost never get all the information they want. In The Things We Make, Billy Hammack says they get around this with rules of thumb, trade-offs, and design freezes [1]. That works until conditions change and an assumption nobody was looking at stops being true [1], [2].

The 737 MAX is a good example. Boeing put larger engines on an older airframe, and the nose began to pitch up at high angles of attack [3]. Redesigning the plane or retraining pilots in simulators would have cost a lot, so Boeing added a software system called MCAS that pushes the nose down on its own [3], [4]. Then came Lion Air Flight 610 (189 killed) and Ethiopian Airlines Flight 302 (157 killed). Investigators pointed to software flaws, weak oversight, and pressure from inside the company [3], [4].

Since the Order of the Engineer asks engineers to put public safety first, I used the Luegenbiehl framework and the ASME Code of Ethics to figure out where things went wrong [2], [5].

## The Three Issues

I started with ten ethical questions and cut them down to three. Each one comes down to who had the power to decide:

- Should the FAA let Boeing engineers certify systems internally?
- Should Boeing engineers hide MCAS from pilots, airlines, and the FAA?
- Should Boeing test pilots and engineers report what they find, and should those reports force a design change?

## Evidence

The facts fall into three groups: material, individual, and organizational [3], [4].

Material: A single Angle of Attack (AOA) sensor sent bad data on both flights. MCAS acted on it and pushed the nose down, and no second sensor checked it [3], [4].

Individual: A Lion Air captain on an earlier flight recovered using non-normal checklists and told engineers about the problem. Nothing was fixed because of it.

Organizational: Boeing assumed pilots would catch uncommanded trim within a few seconds, so it saw no need for extra training. Simulator problems were treated as minor. Boeing also used the FAA's self-certification rules (ODA) to keep MCAS and the optional AOA alerts out of the pilot manuals [3], [4].

## Assumptions and Definitions

Some internal records aren't public, so I had to make a few guesses. I think Boeing went with one AOA sensor because it was simpler and avoided hardware changes that would have triggered simulator requirements [3]. I also think management downplayed how much authority MCAS had to protect delivery schedules and avoid a $1 million per-plane penalty tied to simulator training [3], [4].

Words like transparency, accountability, and integrity mean different things to different people, and that changes the ethical judgment.

Boeing mostly treated them as legal boxes to check. It gave regulators technically accurate information, managed its liability, and protected its brand [4]. Victims' families and FAA investigators care about outcomes instead. They want pilots warned about things their lives depend on, Boeing to own its design flaws, and self-regulation to end so safety is proven by testing.

If accountability only means legal consequences, self-regulation and weak oversight can continue. If it means real changes to policy and the design process, it does a lot more good.

## Ethical Analysis

Here are the stakeholders and ASME canons for each issue [5].

Internal certification: The main stakeholders were Boeing's certification engineers, and FAA reviewers, airlines, pilots, and passengers were affected too. Senior Boeing engineers and senior FAA managers had the final say. Canon 1 (public safety first) and Canon 2 (competence) clash with Canon 4 (faithful agent of the employer, avoiding conflicts of interest) [5]. Public safety should win. If deadlines get in the way of an independent review, engineers should refuse to sign off.

Hiding MCAS: Pilots and airlines carried the direct risk, while Boeing executives decided what got shared. Keeping costs low (Canon 4) clashes with Canon 7 (truthful, objective statements) and Canon 1 [5]. I think Canon 7 takes precedence, because pilots can't fly safely if they don't understand how the plane behaves.

Reporting findings: When a test pilot or engineer sees strange behavior, loyalty to management (Canon 4) runs into public safety (Canon 1) and upholding engineering standards (Canon 10) [5]. They should keep raising the concern until it's fixed, even if that slows the program down.

## Constraints and Fixes

Steps 9 and 10 of the Luegenbiehl framework explain why doing the right thing is hard for one person alone, and what to change in the system [2], [6]. Boeing engineers dealt with heavy schedule pressure, fear of retaliation, unclear FAA delegation rules, information silos, and a top-down culture that discouraged speaking up [3], [4], [6].

Preventing the next failure, whether in aviation or AI systems, takes changes at three levels [2], [6].

Individual: Ethics training that covers loyalty versus safety, solid documentation habits, and "active slow-looking" so people question hidden assumptions before a design freezes [1], [2], [6].

Organizational: Independent safety boards that can halt certification, open communication between teams, real whistleblower protection, and rewards for long-term safety over short-term stock targets [6].

Systemic: An end to conflicted self-certification, better coordination between international regulators, and industry-wide standards so safety never puts a company at a disadvantage [4], [6].

## Conclusion

One bad line of code didn't cause the 737 MAX crashes. Hidden shortcuts, tight schedules, and weak oversight fed into each other until something broke [1], [3], [4]. Technology and society shape each other [2]. Whether engineers are building planes, sustainable products, or AI tools, they should treat ethics and transparency as hard design requirements from the start [2], [5].

## References

[1] B. Hammack, The Things We Make: The Unknown History of Invention from Cathedrals to Soda Cans. Sourcebooks, 2023.

[2] Cornell University MAE 4300, Engineers and Society: Course Themes and Lecture Synthesis, Fall 2026.

[3] U.S. House Committee on Transportation and Infrastructure, The Design, Development & Certification of the Boeing 737 MAX, Sept. 2020.

[4] U.S. Department of Transportation, Office of Inspector General, Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8, Feb. 23, 2021.

[5] ASME, Code of Ethics of Engineers, ASME Policy P-15.7.

[6] H. C. Luegenbiehl, Ethical Decision-Making Framework (Steps 9 and 10): Practical Constraints and Prevention Strategies, MAE 4300 Course Materials.
