# File Rename Tool: The Real Comparison — PowerRename, Advanced Renamer, Filera, Rename.Tools and F2

Renaming one file takes two seconds. Renaming 800 of them takes a tool, and the wrong one either strips your filenames of all meaning or renames things you didn't ask it to touch. So before comparing anything, here are the three things a batch rename tool must get right: show you every old name and new name before anything changes on disk, let you undo the whole batch when you spot the mistake you missed, and refuse to let two files collide into the same name. Every tool below does all three. The differences are in interface, metadata depth, and how much control you get when the simple stuff stops being enough.

Here's the part most roundups won't lead with: all five of the tools worth your time are free. There is no premium tier to unlock, no trial that nags you. The decision is purely about how you like to work.

| Tool | Runs on | How you use it | Standout | Price |
| --- | --- | --- | --- | --- |
| PowerRename | Windows (inside PowerToys) | Right-click in File Explorer | EXIF and file-date tokens, counters, regex | Free |
| Advanced Renamer | Windows, macOS, Linux | Desktop app, 13 renaming methods | Deepest metadata support, GPS city names | Free |
| Filera | Windows, macOS, Linux | Visual task pipeline | Rename entire folder trees with filters | Free |
| Rename.Tools | Any browser | Rule chain in a tab | Zero install, 100% local, script export | Free, open source |
| F2 | Windows, macOS, Linux | Command line | Dry run by default, CSV-based renaming | Free, open source |

One note up front: if you searched this because you're *building* a rename tool rather than using one, skip to the last section — that's the only place money changes hands in this article.

## PowerRename: for people who live in File Explorer

PowerRename ships inside Microsoft's free PowerToys suite. Select files, right-click, choose "Rename with PowerRename," and you get a search field, a replace field, and a live preview pane showing exactly which files match and what they'll become. If you rename something and immediately regret it, Explorer's own undo (Ctrl+Z) reverses the batch.

The basics are honest basics: find-and-replace with an option to match all occurrences or just the first hit, case sensitivity that's off by default, separate toggles for whether the operation touches the filename or only the extension, and four text-casing modes (lowercase, uppercase, title case, capitalize every word).

Where it quietly outclasses most GUI tools is the replace tokens. A few examples straight from the official documentation:

- File creation dates: renaming files with the pattern `$MMM-$DD-$YY-powertoys` turns `powertoys.png` into `Nov-02-20-powertoys.png`.
- Photo EXIF data: `$DATE_TAKEN_YYYY`, `$CAMERA_MODEL`, `$ISO`, `$APERTURE`, `$SHUTTER`, `$FOCAL`, even GPS latitude and longitude can be pulled into the name.
- Counters: `Image_${padding=4;increment=2;start=10}_` turns `a.jpg`, `ab.jpg`, `abc.jpg` into `Image_0010_.jpg`, `Image_0012_b.jpg`, `Image_0014_bc.jpg` — padding, step, and starting number all configurable.
- Random strings and UUIDs, if you need anonymized filenames.

Regex support uses ECMAScript grammar, which is what most modern languages speak. Two details that separate people who've read the docs from people who haven't: capture-group variables like `$1` only work when "Match all occurrences" is enabled, and if you need lookbehind assertions you must switch on the Boost library option in the settings, because the standard library doesn't support them. If you hate writing regex, Microsoft's Copilot can generate the pattern for you from a plain-language description.

For occasional, in-Explorer renaming on Windows, this is the default answer.

## Advanced Renamer: the metadata workhorse

Where PowerRename gives you useful tokens, Advanced Renamer builds its whole identity on file metadata. Its site lists 13 renaming methods, and the idea is that you stack them: add, remove, replace, change case, or construct an entirely new name from what the file knows about itself.

What that means in practice:

- Photos: pull date taken, dimensions, and camera model into the name, including RAW formats from Canon, Nikon, Sony, FujiFilm, and Pentax. EXIF, XMP, and IPTC are all read natively.
- GPS: if your photos or videos carry coordinates, it can reverse-geocode them and insert the city, country, or state — matched against a database of over 100,000 cities. Very few renaming tools do this at all.
- Music: ID3 tags give you artist, album, and genre for structured names, which is the fix for a library full of `track_01.mp3` files.
- Video: codec, resolution, frame rate, and audio bitrate can go straight into the filename, so a media folder becomes scannable at a glance.

Beyond metadata, it handles the plumbing: changing timestamps along with names, copying or moving files into new folders whose names are built from file tags, presets you can save and share, a command-line batch runner for automated jobs, and JavaScript scripting when the built-in methods genuinely can't express what you need. The full batch can be undone after the fact, which matters when a 2,000-file rename goes subtly wrong.

It runs on Windows, macOS, and Linux, comes in more than 30 interface languages including simplified and traditional Chinese, and was updated to version 4.30 in December 2026. For a one-time deep clean of a large media library, this is the tool I'd pick.

## Filera: the pipeline, with no regex required

Filera's pitch is the friendliest of the five: you build a pipeline of rename tasks — find & replace, number sequences, dates, custom text, case conversion — stack them in any order, and watch a live side-by-side preview the whole time. Nothing touches the disk until you say so.

Three things make it more than a toy. Its smart filters let you target files by name, type, date range, or size, with filtered-out files dimmed in the preview and skipped at rename time. It opens entire directory trees and walks subfolders automatically, so a whole library gets renamed in one pass. And you choose the output: rename in place, copy the renamed files to a new directory, or move them.

It's built with Tauri and Rust, so it feels native on Windows, macOS, and Linux with one consistent interface. If regex makes your eyes glaze and Advanced Renamer's 13 methods feel like too much machinery, this is your on-ramp.

## Rename.Tools: no install, nothing leaves your device

This one runs entirely in your browser. You open a local folder, stack up to seven composable rule types — find & replace, regex, sequences, case styles, insert, remove, and custom JavaScript — and every edit updates a live diff preview. Files are never uploaded; renaming and metadata extraction (EXIF capture dates, camera models, audio artist and track tags) happen locally.

It's also the only one of the five with active conflict detection built into the flow: it flags duplicate target names and invalid characters before you can execute, then gives you undo/redo after the fact. When your environment can't rename directly, it exports ready-to-run Bash or PowerShell scripts — including a reverse undo script.

Two caveats most reviews skip:

1. Direct renaming works in desktop Chromium browsers (Chrome, Edge, Brave, Arc) because it relies on the File System Access API. On Safari or Firefox, you're in script-export mode.
2. It's free and open source under AGPL-3.0, but one optional feature does send data out: TMDb lookups send your search terms to TMDb. Everything else stays on your machine.

Their own demo of a video cleanup is a good taste of the workflow: one regex plus a find-and-replace plus title casing turns `breaking.bad.s01e01.720p.mkv` into `Breaking Bad S01E01.mkv` across a whole season.

## F2: for people who'd rather type than click

F2 is the command-line option, written in Go, MIT-licensed, and actively developed since 2020 with prebuilt binaries for every platform. Its defining choice is that a dry run is the default: every invocation shows you the planned renames and waits, and nothing changes until you confirm. Instead of a preview pane, you get a plan you can eyeball or pipe into a script.

It supports EXIF and ID3 variables like the GUI tools, full regex, automatic conflict detection and resolution, and undo after execution. Two capabilities set it apart for automation work: renaming from a CSV file (map old names to new names in a spreadsheet — ideal when the new names come from a human or a translation), and pair renaming. If renames are one step inside a larger script or a recurring job, this is the right shape of tool.

## Which one should you actually use

- Rename things by hand, occasionally, on Windows → PowerRename. It's already one right-click away once PowerToys is installed.
- Clean up a big photo, music, or video library based on what's inside the files → Advanced Renamer. The metadata depth, especially GPS city names, is unmatched here.
- Want a visual tool that handles whole folder trees without touching regex → Filera.
- Can't or don't want to install anything, or you're on a locked-down work machine → Rename.Tools in a Chromium browser.
- Automating renames as part of scripts or repeatable workflows → F2.

You'll notice there's nothing to buy anywhere in that list, and that's not a rounding error — it's the actual state of this category in 2026. Paying for a file rename tool today means paying for something the free options already do better than most paid ones did five years ago.

## The one case where money is involved: building your own

Every tool above started the same way: one developer got annoyed enough at their own file chaos to build the fix, then shipped it. F2, Filera, and Rename.Tools are all solo-developer projects. So if part of why you searched this term is that you're sketching your own rename utility, the question isn't which tool to use — it's how to sell yours without drowning in payment plumbing.

A small utility sold globally is a compliance problem wearing a product costume. Every sale means VAT, GST, or sales tax somewhere, invoices, fraud screening, chargebacks. This is what a merchant of record is for: the platform becomes the legal seller, handles tax collection and remittance, issues compliant invoices, and takes on chargebacks so you don't register in fifty countries.

Creem is a merchant of record aimed exactly at this crowd — indie developers selling software and digital products. Its pricing page shows a single plan, which makes the table short:

| Plan | Price | Billing | What's included | Get started |
| --- | --- | --- | --- | --- |
| Pay as you go | 3.9% + $0.40 per successful transaction | No monthly fee, no setup fee | Tax collection and remittance in 50+ countries, automatic invoices, fraud screening and chargeback handling, subscriptions / usage-based billing / credit wallets / seat pricing, built-in affiliate programs and revenue splits, payouts on the 1st and 15th to a bank account or USDC wallet, MCP server, API, CLI and webhooks | [ Creem's affiliate program — my referral link](https://www.creem.io/affiliate?code=AFFPITIGS8RX) |

A fair comparison, using the numbers from Creem's own pricing page: Stripe charges 2.9% + $0.30 per transaction, so roughly $0.40 less per $100 sale — but taxes, compliance, invoicing, and subscriptions are then your problem, usually via more third-party tools. Paddle and Polar are the other established merchant-of-record names, and they're worth comparing if this route interests you. On pure fee percentage for a simple, single-market setup, Creem is not the cheapest option on the board, and it would be dishonest to pretend otherwise. What you're paying the premium for is not owning the tax and chargeback machinery.

Now the part almost no affiliate page will tell you. Trustpilot reviews of Creem, and a detailed independent review from December 2026, surface a consistent set of complaints: sellers whose accounts were approved, took sales, and were then closed with funds still in the balance; generative AI tools repeatedly flagged as a "high risk" category; a flat $25 chargeback fee one seller called uncontestable. Creem's own merchant terms back some of the structural concern — the platform can hold payouts for up to 90 days while investigating a suspected issue, and can suspend or close an account without prior notice. None of this is disqualifying, and plenty of reviews describe fast payouts and clean setup. But if you sell generative AI, expect sudden traffic spikes from a launch, or couldn't survive a month of revenue sitting frozen, read the terms before you build your business on it.

Full disclosure: that link is an affiliate link. It takes you to Creem's affiliate program with my referral code attached, and if you sign up through it, I earn a referral bonus at no cost to you. It doesn't change your pricing or your terms — the 3.9% + $0.40 is the same number the public pricing page shows. The reason I'm comfortable putting it in an article about free tools is that this is the only purchase decision anywhere in this topic where spending money makes sense.

## The bottom line

For renaming files, download nothing you have to pay for. PowerRename if you're a Windows Explorer person, Advanced Renamer if metadata is the job, Filera if you want visual and simple, Rename.Tools if you want browser-only and private, F2 if you live in a terminal. All five have previews, all five have undo, and all five cost nothing.

And if the search brought you here because you're the next person to build one of these — the renaming problem is already well solved by free tools, so make sure your tool does something they don't, and don't let tax compliance eat your margin before the first sale lands.
