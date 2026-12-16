*[Versión en español](Guía-para-editores)*

This guide explains how to translate and review subtitles in Pautado. It uses the English interface texts; to switch language, use the language menu in the header.

## How the work is organised

- **Project**: a series, a film or any other production. It has its members and its subtitling rules.
- **Media**: each episode or film in the project. They can be grouped (for example, "Season 1") and numbered.
- **Translation**: a media's subtitles from one language into another, for example *English → Spanish*. One media can have several.
- **Subtitle**: each line, with its in and out times, the original text and its translation.

## Roles

Everyone has a role in each project. Each role can do everything the previous one can, and more:

| Role | What it can do |
|---|---|
| **Translator** | Translate while the translation is *In progress*, and send it to review. |
| **Reviewer** | Also create translations, import files, edit during review, approve or send back to translation, and release locked subtitles. |
| **Owner** | Also add and edit media, manage members and invitations, change the subtitling rules and reopen an approved translation. |

## Translation statuses

```
In progress ──(translator: Send to review)──▶ In review ──(reviewer: Approve)──▶ Approved
     ▲                                            │                                 │
     └──(reviewer: Send back to translation)──────┘◀────(owner: Reopen review)──────┘
```

- **In progress**: translators translate (and so can reviewers and owners).
- **In review**: only reviewers and owners can edit. Translators can read it.
- **Approved**: nobody can edit it. An owner can reopen the review if something needs changing.

The status changes with the buttons in the editor's header (*Send to review*, *Approve*, *Send back to translation* or *Reopen review*); each person only sees the ones their role allows.

## Starting a translation

1. On the media, click **New translation** and choose the **From** and **Into** languages with tags such as `en`, `es`, `es-419` or `pt-BR`.
2. Open the translation and click **Import file** to load the original **SRT** or **WebVTT** file. Pautado detects the file's encoding and reports any lines it could not read.
3. Importing again **replaces every subtitle**, translated text included; Pautado asks before doing it.

Files can only be imported while the translation is *In progress*, by reviewers and owners.

## Translating

1. Click the text in the translation column (or *Not translated yet*). The line opens for editing and is **locked** for everyone else while you have it open.
2. Type the translation. Below it you see, live:
   - the **characters in each line** against the maximum (CPL);
   - the **reading speed** against the maximum (CPS).

   They turn red when they go over the limit.
3. Save:

| Action | Button | Keyboard |
|---|---|---|
| Save and open the next line | **Save and next** | `Ctrl` + `Enter` (`⌘` + `Enter` on a Mac) |
| Save and stay on the line | **Save** | `Ctrl` + `S` (`⌘` + `S` on a Mac) |
| Discard the changes | **Cancel** | `Esc` |

If you open another line with unsaved changes, Pautado saves the previous one first.

### Changing the timing

While you edit a line, its start and end in the **Time** column become fields. Type them as `hours:minutes:seconds,milliseconds`, for example `00:01:02,500`. The duration and CPS update as you type, and they are saved with the same buttons. If the end comes before the start, or a time cannot be read, Pautado explains it and does not save.

## Finding lines

- **Filters**: *All*, *Untranslated*, *Issues* and *Edited by me*, each with its count.
- **Search**: the search box finds text in the original and the translation, ignoring case and accents, together with the chosen filter. `Esc` clears it. The line you are editing stays in view even if it does not match.

The counter in the header (*12/340 translated*) shows the progress.

## Quality warnings

Pautado checks each subtitle against the project's rules and shows the warnings under the line. The defaults are:

| Warning | Default |
|---|---|
| Reading speed | max. 17 CPS |
| Characters per line | max. 42 |
| Lines per subtitle | max. 2 |
| Time on screen | between 0.833 s and 7 s |
| Gap after the previous one | min. 83 ms |
| Overlap with the previous one | not allowed |
| Ends before it starts | not allowed |

An owner can change these limits in the project's **Settings → Subtitling rules**. The *Issues* filter shows only the lines with a problem.

## Working as a team

Pautado works in real time: other people's changes appear on your screen without reloading.

- **A line someone else is editing** shows *"Ana is editing"* and cannot be opened until they save it, cancel or close the tab.
- **A reviewer can release** a locked line with **Release**, for example when someone left it open and went away.
- **If your line is taken over while you edit it**, you see *"Ana took over this subtitle. Copy your text before closing."* Your draft stays there so you can copy it.
- **If someone saved the same line while you had it open**, Pautado does not overwrite their version when you save: it shows their text and asks you to check yours and save again.
- **If the translation changes status** and you can no longer edit, your editing closes with a notice.
- **Offline**: if the connection drops, a notice says so and other people's changes pause until it comes back.

## Downloading the subtitles

**Download** offers the **translation** or the **original**, as **SubRip (.srt)** or **WebVTT (.vtt)**. Untranslated lines are left out of the translation.

## Inviting someone (owners)

In the project's **Members**:

- **Add someone with an account**: type their email address and choose their role.
- **Invite with a link**: choose the role, how many days it lasts and how many people can use it. Copy the link when you create it, because it is not shown again. Whoever opens it can join even without an account yet. Links can be **revoked** at any time.

From there you can also change each member's role or remove them from the project. Their earlier edits are kept.

## Your account

In **Your account** you can change your name and password, sign out on all your devices, **download a copy of your data** and delete your account.
