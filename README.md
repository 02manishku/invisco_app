<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
  <img src="images/logo-light.png" alt="Invisco" width="190">
</picture>

# Invisco: AI interview helper for Windows

Practise for an interview out loud. Invisco hears the question, writes it down on your own computer, and drafts a short first answer from your résumé and the job description.

**[Download for Windows](https://invisco.vercel.app/download)** · [Website](https://invisco.vercel.app/) · [Guide](https://invisco.vercel.app/guide) · [All versions](https://github.com/02manishku/invisco_app/releases)

Windows 10 and 11, 64-bit. Free to download, with a few free answers every day.

![Invisco shows the interview question and a short answer based on the résumé](images/resume.jpg)

## What it does

- **Live transcript.** Both sides of a mock interview, recognized on your PC. Your audio is not uploaded.
- **Answers from your own background.** Add a résumé and a job description, and the draft uses them. It gives the answer first, then the reason.
- **Many question types.** Behavioural, technical, system design, coding on screen and multiple choice.
- **Before the interview.** Practice questions for a role, a résumé builder and a job-description checker.
- **After the interview.** A debrief with your speaking time, answer length and filler words, plus a history you can search.

| Live transcript | Coding and screen questions | Session debrief |
| --- | --- | --- |
| ![Live transcript of an interviewer and a candidate](images/transcript.jpg) | ![A coding question with approach, code and complexity](images/coding.jpg) | ![Debrief with length, questions heard, words per answer and fillers](images/debrief.jpg) |

## Install

1. Get the installer from the [download page](https://invisco.vercel.app/download) or from [Releases](https://github.com/02manishku/invisco_app/releases/latest).
2. Open it. Windows may say "Windows protected your PC", because the installer is new and not yet signed with a paid certificate. Choose **More info**, then **Run anyway**.
3. The installer is small. It downloads the rest of the app, a little over 1 GB, and opens Invisco when it is done.

You can check the file first. The download page shows its SHA-256, and this command prints yours:

```powershell
Get-FileHash ".\Invisco-Setup-*.exe" -Algorithm SHA256
```

## How accurate is the speech recognition?

We tested 12 speech engines on 494 real recordings, including Indian English. The figures are the share of words each engine got wrong, so lower is better.

| Engine in Invisco | All recordings | Indian English |
| --- | --- | --- |
| Fast English (optional download, about 520 MB) | 9.7% | 10.5% |
| Whisper Small (included, many languages) | 15.0% | 18.0% |

The [full test](https://invisco.vercel.app/indian-english-speech-recognition) has every engine, the method and its limits.

## Questions

**Is it free?** It is free to download and gives a few free answers every day. One-time passes add more and never renew by themselves.

**Does my audio leave my computer?** No. Speech is recognized on your PC. To write an answer, Invisco sends text over the internet: the question, recent conversation text and the context you chose to include. If you ask about something on your screen, it also sends that picture.

**Is there a Mac, phone or browser version?** Not yet.

**Is this open source?** No. This repository holds the installer files and this page.

**Can I use it in a real interview?** Invisco is made for practice: mock interviews, practice tests and self-study. Use it openly, and only where everyone agrees that AI help is allowed.

## Useful reading

- [What is an AI interview helper, and how do you choose one?](https://invisco.vercel.app/ai-interview-helper)
- [What to do when your mind goes blank in an interview](https://invisco.vercel.app/mind-goes-blank-in-interview)
- [Speech recognition for Indian English: 12 engines tested](https://invisco.vercel.app/indian-english-speech-recognition)

Found a problem? [Contact us](https://invisco.vercel.app/contact) or [open an issue](https://github.com/02manishku/invisco_app/issues).
