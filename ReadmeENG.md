\# Quiet Signal (조용한 신호)



A visual novel built for \*\*Red Star OS 3.0 (붉은별 OS)\*\* — the North Korean Linux

distribution based on Fedora, with the old "Naenara" browser (내나라, running on the

Firefox engine).



\## What it is



Pyongyang, November. Night-shift operator Li Sun-hui finds a hidden file on

Terminal No. 17, created on the day her brother fell silent. A poem, an encrypted

archive, weather reports from a "closed" station by Lake Chon on Mount Paektu —

and an inspector who reads the logs more carefully than one would like.



\- \*\*60 story nodes\*\*, 3 chapters, branching, and \*\*4 endings\*\* (gray, true, bittersweet, bad).

\- The look is an application window in the style of Red Star OS itself: a menu bar with a red

&#x20; star, "traffic-light" window buttons, a status bar, and a system boot screen.

\- All graphics (4 backgrounds + 2 characters) are embedded in the file. No external resources.



\## Mechanics



| Mechanic | How it works |

|---|---|

| \*\*Trace\*\* | The system remembers risky actions: copying files (Red Star watermarks!), lying to the inspector, unnecessary requests, wrong passwords. At trace ≥ 4 an inspection begins; at ≥ 7 it becomes harsh. |

| \*\*Resolve\*\* | Bold choices that are honest with yourself. The boldest step in the finale requires ≥ 5. |

| \*\*Inspector's trust\*\* | A hidden counter. Honesty and openness can save you even with a high trace. |

| \*\*Puzzle\*\* | The archive password is an acrostic from the poem (the first letters of each line). 3 attempts; each mistake leaves a trace. |

| \*\*Saves\*\* | Autosave, 3 slots, and transfer via a "save code" in a text file — in case the browser doesn't store localStorage. |

| \*\*Endings gallery\*\* | Unlocked endings are remembered between sessions. |



Controls: click / `Space` / `Enter` — next; `1–9` — choose an option; `Esc` — close a window.



\## Running on Red Star OS 3.0



1\. Copy `tihiy\_signal.html` to the machine (USB stick, internal disk — whatever works).

2\. Open the file in the "Naenara" browser: menu "File → Open File…" or by

&#x20;  double-clicking in the file manager.

3\. If JavaScript is disabled, enable it in the browser settings.



Technical constraints are respected: a single self-contained HTML file (\~370 KB),

ES5-level JavaScript (works on Firefox 3.6+), CSS with `-moz-` prefixes,

no flexbox, no external fonts, libraries, network, or plugins. It also works in any

modern browser on any OS. Screen resolution: 1024×768 and up.



Note: Cyrillic is rendered with the system font; if the Red Star OS build has no

Cyrillic glyphs, text may appear as Latin fallback substitutions —

this is a limitation of the OS fonts themselves, not of the game.



\## Files



\- `tihiy\_signal.html` — the game (the only file you need).

\- `README.md` — this document.



All characters and events are fictional. This is a work of art, not a

documentary account of real people or institutions.

