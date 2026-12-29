# Talvio MCP server

Talvio ([talvio.co](https://www.talvio.co)) is a resume builder for every job application: one profile, a resume for each job, and a tracker for every application.

Its MCP server lets the AI assistant you already use work in your Talvio account. Build resumes from your Talvio career profile, tailor them to a job post, get the PDF and track your job applications. Your assistant is told to write only from your Talvio profile and what you tell it, and you approve a preview before anything is saved.

This repository documents the server. The server itself is hosted by Talvio, so there is nothing to install or run.

| | |
| --- | --- |
| Server address | `https://api.talvio.co/mcp` |
| Transport | Streamable HTTP (remote server) |
| Sign-in | OAuth, with your Talvio account |
| API key, client ID, client secret | None. Leave those fields empty. |
| Cost | Free on every Talvio plan, including Free |

## Contents

- [Connect your assistant](#connect-your-assistant)
- [What you can ask](#what-you-can-ask)
- [Tools](#tools)
- [Writing guides](#writing-guides)
- [What the assistant can and cannot do](#what-the-assistant-can-and-cannot-do)
- [Who writes the resume](#who-writes-the-resume)
- [Cost and limits](#cost-and-limits)
- [Your data](#your-data)
- [If something does not work](#if-something-does-not-work)
- [Links](#links)

## Connect your assistant

Any assistant that supports remote MCP servers with sign-in can connect. You need the server address and a Talvio account. You can create the account while you connect.

1. Open your assistant's settings. Look for Connectors, Apps, Integrations or MCP servers.
2. Add a custom server. It may be called a custom connector or a remote MCP server. Paste `https://api.talvio.co/mcp`.
3. Leave the other fields empty.
4. Sign in to Talvio when the assistant opens Talvio's sign-in page.
5. Talvio shows what the assistant will be able to read and change. Choose Allow.

Step-by-step guides:

| Assistant | Guide | Who can connect |
| --- | --- | --- |
| ChatGPT | [talvio.co/mcp/chatgpt](https://www.talvio.co/mcp/chatgpt) | ChatGPT Business, Enterprise or Edu. OpenAI allows custom MCP servers on these plans only. |
| Claude | [talvio.co/mcp/claude](https://www.talvio.co/mcp/claude) | Every Claude plan. The Free plan allows one custom connector. |
| Grok Bot | [talvio.co/mcp/grok](https://www.talvio.co/mcp/grok) | Plans that include Grok Bot. Talvio lists the connection as Cursor, because Grok Bot connects through Cursor's service. |
| Any other | [talvio.co/mcp](https://www.talvio.co/mcp) | Any client that supports Streamable HTTP and OAuth. |

### For developers

The server supports OAuth with dynamic client registration, so a client registers itself and no client ID has to be issued by hand.

In Claude Code:

```bash
claude mcp add --transport http talvio https://api.talvio.co/mcp
```

For a client that takes a JSON configuration, the entry usually looks like this. Field names differ between clients, so check your client's documentation.

```json
{
  "mcpServers": {
    "talvio": {
      "type": "http",
      "url": "https://api.talvio.co/mcp"
    }
  }
}
```

## What you can ask

- "Tailor my resume to this job post." The assistant reads your profile and the post, writes the resume, shows you a preview and saves it with the job in your applications.
- "Make a general resume for product design roles." It suggests templates and builds the resume from your profile.
- "Fill my Talvio profile from this resume." It reads your old resume and proposes the profile. It asks before it saves.
- "Which applications am I waiting to hear from?" It reads your applications and can update them.

## Tools

The server has 19 tools. Reading and writing are separate tools, and no tool deletes anything.

### Profile

| Tool | Type | What it does |
| --- | --- | --- |
| `talvio_get_profile` | Read | Reads your career profile and lists what it is missing. |
| `talvio_get_profile_schema` | Read | The format of a profile, with its limits. |
| `talvio_save_profile` | Write | Creates your profile or changes it. Adds and edits entries; never removes one. |

### Resumes

| Tool | Type | What it does |
| --- | --- | --- |
| `talvio_list_templates` | Read | The resume templates, with who each one suits and a preview image. |
| `talvio_get_resume_schema` | Read | The format of resume content and the size limits for a PDF. |
| `talvio_list_resumes` | Read | Your saved resumes, without their content. |
| `talvio_get_resume` | Read | One saved resume with its full content. |
| `talvio_preview_resume` | Write | Draws a resume as watermarked page images, exactly as Talvio will lay it out. Saves no resume and uses no PDF. |
| `talvio_create_resume` | Write | Saves a new resume. For a resume tailored to a job, it also adds the job to your tracker. |
| `talvio_update_resume` | Write | Changes a saved resume. A resume that already has a PDF keeps it; the change is saved as a new copy. |
| `talvio_generate_resume_pdf` | Write | Makes the PDF of a saved resume and returns its download link. Counts against your daily PDF limit. |

### Job applications

| Tool | Type | What it does |
| --- | --- | --- |
| `talvio_list_applications` | Read | The applications on your tracker, with stage, dates and the resume sent. |
| `talvio_get_application` | Read | One card: the job post, links, notes and stage history. |
| `talvio_create_application` | Write | Adds a card for a job you are applying to. |
| `talvio_update_application` | Write | Moves a card to another stage, or changes its dates, next step, links or resume. |
| `talvio_add_application_note` | Write | Adds a dated note to a card. |

### Account and writing guides

| Tool | Type | What it does |
| --- | --- | --- |
| `talvio_get_account` | Read | Your plan, how many new PDFs you can make today and when the count resets. |
| `talvio_list_skills` | Read | Talvio's writing guides, with the ones that fit the task marked as recommended. |
| `talvio_get_skill` | Read | One writing guide in full. |

## Writing guides

The server carries a set of writing guides, called skills, for an assistant that has none of its own. Each one covers one job:

- **Resumes:** `resume-tailor`, `resume-bullet-writer`, `resume-quantifier`, `resume-section-builder`, `resume-ats-optimizer`, `job-description-analyzer`
- **By field or career stage:** `tech-resume-optimizer`, `executive-resume-writer`, `academic-cv-builder`, `creative-portfolio-resume`, `career-changer-translator`
- **Around the application:** `cover-letter-generator`, `application-form-filler`, `cold-email-writer`, `linkedin-profile-optimizer`, `reference-list-builder`, `portfolio-case-study-writer`
- **Interviews and offers:** `interview-prep-generator`, `salary-negotiation-prep`, `offer-comparison-analyzer`

## What the assistant can and cannot do

It can:

- Read your profile, your resumes, the templates and your applications.
- Change your profile, save and update resumes, create PDFs, and add or update applications.

It cannot:

- Delete anything.
- Share a resume.
- Change your plan or billing, or close your account.
- Apply to jobs for you. You send every application yourself.

## Who writes the resume

Your assistant writes the resume, with its own model. Talvio stores it, lays it out in a template and makes the PDF.

Talvio tells the assistant to use only what is in your profile and what you tell it, to confirm every number it estimated with you, and to show you a preview before it saves. Talvio does not check the text the assistant wrote. Read every resume before you send it, and correct anything that is not accurate.

This is different from tailoring inside the Talvio app, where Talvio's own check compares the resume with your profile and lists what the job post asks for and your profile doesn't show as a gap.

## Cost and limits

- Connecting an assistant is free on every Talvio plan and uses no Talvio AI credits.
- Every account can create 1 new resume PDF a day for free. Paid plans allow more. See [talvio.co/pricing](https://www.talvio.co/pricing).
- Previews do not count. Downloading a PDF you already made does not count.
- Each PDF the assistant creates counts toward your daily limit, the same as in the app. The count resets every day at 00:00 UTC.

## Your data

- Talvio only reads and changes the account you sign in with.
- When your assistant reads from Talvio, that content goes to the company that runs the assistant, under its privacy policy.
- You can remove an assistant at any time in Connected apps in your Talvio account. It loses access straight away, and your resumes stay.
- Talvio's privacy policy: [talvio.co/privacy-policy](https://www.talvio.co/privacy-policy).

## If something does not work

| What you see | What to do |
| --- | --- |
| Your assistant cannot add the server. | It may not support remote MCP servers with sign-in. Check its help pages. |
| It asks for an API key or a client ID. | Talvio has none to give. Leave the field empty and sign in when asked. |
| It does not use Talvio. | Mention Talvio in your request, and check that the connection shows as connected. |
| It reads but does not save. | Approve the confirmation your assistant shows, and check that Talvio's saving tools are not blocked in its settings. |
| It says the PDF limit is reached. | Your Talvio plan has a daily PDF limit. Previews do not count. |
| Sign-in keeps coming back. | Remove Talvio in your assistant, add it again and sign in once more. |

## Links

- Website: [talvio.co](https://www.talvio.co)
- MCP guide: [talvio.co/mcp](https://www.talvio.co/mcp)
- Pricing: [talvio.co/pricing](https://www.talvio.co/pricing)
- Terms: [talvio.co/terms](https://www.talvio.co/terms)
- Support: [contact@talvio.co](mailto:contact@talvio.co)
