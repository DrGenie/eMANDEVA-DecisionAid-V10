eMANDEVAL Future, version 4.1.0
A vaccine mandate decision aid for Australia, France and Italy.

This is a ground up rebuild focused on accessibility, ease of use and a
commercial grade interface. The calculation engine is carried over unchanged
from the earlier validated version, so the numbers are the same. Everything
around it is new.

----------------------------------------------------------------------
WHAT THE TOOL DOES
----------------------------------------------------------------------
You choose a country and a mandate design. The tool estimates:
- how many people would support that mandate, shown on a support meter
- how many lives it could save, and the money value of that benefit
- total cost, net benefit and the benefit to cost ratio, if you add costs
- other health effects, and how design choices trade off in lives saved

You build a design on the left, then select Apply and view results.

----------------------------------------------------------------------
NEW IN VERSION 4.1.0
----------------------------------------------------------------------
A clear apply step
- Build your design, then press "Apply and view results". You always know
  when a change has taken effect.
- While you have changes waiting, a "Changes not applied" marker and a
  reminder banner appear, so nothing happens silently.
- The slider and other controls still show their own values live as you move
  them, so they feel responsive.

Stronger charts, readable without colour
- Each chart has a short plain language interpretation next to it.
- Each chart shows its unit clearly, for example percent of people, local
  currency, lives per 100,000, or the benefit to cost ratio.
- Each bar is labelled with its value, so the charts can be read in greyscale
  or by people who do not distinguish colours. Colour is never the only cue.
- Each chart has a data table you can show or hide, and the same table is
  available to screen readers.
- Each chart can be exported two ways: a PNG image, and a CSV of the data.

Draft a policy report with an assistant
- A new "Turn this into a policy report" section builds a clear, detailed
  prompt from your current option and any saved options.
- Choose a short brief, a detailed brief, or a comparison memo.
- Copy the prompt, or open it directly in ChatGPT, Copilot or Gemini.
- Nothing is sent automatically. The prompt only contains the figures on
  screen, and it tells the assistant not to invent numbers and to treat the
  support figures as estimates of acceptability, not forecasts.

A guided tour that works
- The tour now spotlights each part of the screen with a clear ring and a
  dimmed surround, and walks through building, applying, reading support,
  adding costs, comparing and drafting a report.

Carried over from 4.0.0
- Plain language throughout, a "What this means" summary, quick start
  examples and a glossary.
- Full keyboard support, visible focus, a four step text size control and a
  high contrast mode, both remembered between visits, and reduced motion
  respected.
- Your current work is saved in this browser and restored when you return.
- A share link recreates the exact option for a colleague.
- Saved options compared side by side, exported to a spreadsheet or a
  briefing document, copied as a summary, or printed to PDF.

Accurate and reproducible
- The support estimate for a given design is identical every time.
- Lives saved outside the study range of 10 to 40 per 100,000 are flagged as
  an extrapolation in the results, the summary, the spreadsheet and the
  briefing document.

----------------------------------------------------------------------
FILES
----------------------------------------------------------------------
- index.html         The tool
- styles.css         The design system and responsive, accessible styles
- app.js             The calculation engine and all interaction logic
- methodology.html   Plain language method and data, with the detail a level down
- README.txt         This file

----------------------------------------------------------------------
DEPLOYMENT ON GITHUB PAGES
----------------------------------------------------------------------
Upload all files to the repository root, or replace the existing files. No
build step or server is needed. After deploying, hard refresh with
Control or Command, Shift and R to clear any cached older version.

The only external item is Chart.js, loaded from a public CDN. Everything else
is self contained. Saved options and preferences live in this browser only and
are never sent anywhere. The report feature opens the assistant website in a
new tab and copies the prompt for you to paste; it does not send anything on
its own.
