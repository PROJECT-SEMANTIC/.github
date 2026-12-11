<table>
<tr><th>Light theme</th><th>Dark theme</th></tr>
<tr>
<td><img src="logo/semantic-wordmark.svg" alt="SEMANTIC wordmark, light theme" width="380"></td>
<td><img src="logo/semantic-wordmark-on-dark.svg" alt="SEMANTIC wordmark, dark theme" width="380"></td>
</tr>
</table>

# SEMANTIC design language

From sêma to sêmata. The visual language of SEMANTIC, for everything the project makes: the platform (Planner, Controller, Review, Dashboards, Report), slide decks, documents, posters and this organisation's pages.

This folder holds the reference and the files to use it:

| File | What |
|---|---|
| [`tokens.json`](tokens.json) | All tokens: colours for the light and dark theme, type scale, spacing, radius, shadow |
| [`tokens.css`](tokens.css) | The same tokens as CSS custom properties, with the dark theme and the type classes |
| [`semantic.css`](semantic.css) | Base components: button, status badge, step chip, identity tag, Review timeline |
| [`logo/`](logo) | Wordmark and mark, as vector files with outlined letters |
| [`images/`](images) | The diagrams shown on this page, each in a light and a dark version |

Version 1, December 2026.

## The idea

A **sêma** is an elementary signal with a timestamp and a confidence: "the child looks at the ball". A **sêmata** is a clinical behaviour built from several sêma: "joint attention". The whole language follows that relation:

- **Thickness says sêma or sêmata.** Thin bars are signals (6px), full bars are meaning (16px).
- **Colour says who.** The Subject is yellow, caregivers are blue, Objects are red. When they do something together, their colours mix.
- **The person decides.** Every automatic result is a proposal that the Practitioner accepts, corrects or rejects.

## Logo

The wordmark is SEMANTIC set in Sora Bold. Its **E is made of three bars**, like a row of the Review timeline.

| File | Use |
|---|---|
| [`semantic-wordmark.svg`](logo/semantic-wordmark.svg) | Default, on paper and light backgrounds |
| [`semantic-wordmark-on-dark.svg`](logo/semantic-wordmark-on-dark.svg) | On ink and in the dark theme |
| [`semantic-wordmark-mono-ink.svg`](logo/semantic-wordmark-mono-ink.svg) | One colour, ink |
| [`semantic-wordmark-mono-paper.svg`](logo/semantic-wordmark-mono-paper.svg) | One colour, paper, on photos and coloured fills |
| [`semantic-mark.svg`](logo/semantic-mark.svg) | The E on an ink tile: app icon, favicon, avatar |
| [`semantic-mark-light.svg`](logo/semantic-mark-light.svg) | The E on a paper tile |

- **Clear space:** the height of the E's middle bar on every side.
- **Minimum size:** wordmark 96px wide on screen, 25mm in print. Below that, use the mark (minimum 16px).
- **Never:** recolour the bars, separate the E from the word, set the name in another font, add effects, or put the colour wordmark on a coloured fill (use a mono version).
- In running text the name is written SEMANTIC, plain.

## Colour

The interface itself is ink on paper. Hue appears only where it carries data: **who** did something, or **who with whom**.

### Neutrals and actions

| Token | Light | Dark | Role |
|---|---|---|---|
| `bg-page` | `#F7F2EC` | `#1C1613` | Paper: page and slide background |
| `bg-surface` | `#FFFCF8` | `#251E1A` | Cards, panels, inputs |
| `text` | `#2E2420` | `#F2EAE2` | Ink: text and headings |
| `text-secondary` | `#5E504A` | `#CDBFB4` | Supporting text |
| `border` | `#E2D6CA` | `#463A35` | Hairlines, timeline tracks |
| `action` | `#2E2420` | `#F2EAE2` | Primary button, step chips |

Buttons, chips and focus rings are ink. Never use pure white or pure black.

### Actors and interactions: the painter's model

The three kinds of actor are the three painter's primaries, in muted tones. When actors act together, the bar takes the mix of their colours.

<table>
<tr><th>Light theme</th><th>Dark theme</th></tr>
<tr>
<td><img src="images/painter-model-light.svg" alt="Painter's model, light theme" width="420"></td>
<td><img src="images/painter-model-dark.svg" alt="Painter's model, dark theme" width="420"></td>
</tr>
</table>

| Actor or interaction | Token | Light | Dark |
|---|---|---|---|
| Subject | `actor-subject` | `#C28A1E` ochre | `#DAB06C` |
| Practitioner | `actor-practitioner` | `#3E6A8A` slate | `#9ABCD7` |
| Parent | `actor-parent` | `#405A8B` ink blue | `#A1B8E1` |
| Other adult | `actor-other-adult` | `#3B7F7A` teal | `#91C3BE` |
| Object | `actor-object` | `#9C433F` brick | `#ECA19A` |
| Subject + caregiver | `mix-subject-caregiver` | `#5E7047` olive, the SEMANTIC green | `#A2B17F` |
| Subject + Object | `mix-subject-object` | `#A9532F` terra | `#DC926F` |
| caregiver + Object | `mix-caregiver-object` | `#7A4E73` plum | `#CFAAC8` |
| All three | `mix-all` | `#463A35` ink brown | `#CDBFB4` |

<table>
<tr><th>Light theme</th><th>Dark theme</th></tr>
<tr>
<td><img src="images/actors-light.svg" alt="Actor and interaction colours, light theme" width="420"></td>
<td><img src="images/actors-dark.svg" alt="Actor and interaction colours, dark theme" width="420"></td>
</tr>
</table>

- The three caregivers are blues of equal weight. They are close by design, so the label always says which one.
- sêmata follow the same rule: joint attention involves the Subject, a caregiver and an Object, so its bar is `mix-all`.
- Each actor and interaction has a `-tint` token for tags and legends.

### States: shape and word

States never use hue, so they never collide with actors.

| State | Badge | On the timeline |
|---|---|---|
| Validated | filled dot + word | full bar |
| To review | hollow dot + word | outlined, empty bar |
| Rejected | dash + word | dashed outline |
| Queued, running | word only | |

### Identity wheel

Twelve hues of the standard colour wheel, toned down to the same lightness and saturation, each with a 50 to 900 ramp (`<hue>-<step>`) and the `id-<hue>` and `id-<hue>-tint` tokens. The actors and interactions use eight of them; Moss, Sage, Heather and Clay rose are free for concepts in decks and charts, always with a legend.

<table>
<tr><th>Light theme</th><th>Dark theme</th></tr>
<tr>
<td><img src="images/identity-wheel-light.svg" alt="Identity wheel, light theme" width="420"></td>
<td><img src="images/identity-wheel-dark.svg" alt="Identity wheel, dark theme" width="420"></td>
</tr>
</table>

| Tier | Hues |
|---|---|
| Primary | Brick (red), Moss (green), Ink blue (blue) |
| Secondary | Teal (cyan), Plum (magenta), Ochre (yellow) |
| Tertiary | Terra (orange), Olive (chartreuse), Sage (spring green), Slate (azure), Heather (violet), Clay rose (rose) |

### Accessibility

- Every text token reaches 4.5:1 on its background in both themes; control borders and focus rings 3:1.
- Colour is never the only signal: every timeline row has a label, sêmata are thicker than sêma, states have a shape and a word.
- `actor-subject` (ochre) is not a text colour on paper: write the word in `text` next to its dot.

## The Review timeline

<table>
<tr><th>Light theme</th><th>Dark theme</th></tr>
<tr>
<td><img src="images/timeline-light.svg" alt="Review timeline, light theme" width="420"></td>
<td><img src="images/timeline-dark.svg" alt="Review timeline, dark theme" width="420"></td>
</tr>
</table>

- sêmata rows on top (16px bars), sêma rows below (6px bars, centred).
- Every bar takes its actor's colour, or the mix for an interaction.
- The row label names the actors and the channel (gaze, speech, touch); time is in `mono`.
- Selected bar: 2px ink outline.

## Typography

- **Sora** for everything people read: titles, text, interface. Weights 400, 600, 700.
- **JetBrains Mono** for data: timestamps (`00:04:12.480`), confidences (`0.82`), ids, file names.
- Both are on Google Fonts and load through `tokens.css`.

| Style | Size / line | Weight | Use |
|---|---|---|---|
| `display` | 56 / 60 | 700 | Covers |
| `h1` | 40 / 48 | 700 | Page title |
| `h2` | 30 / 38 | 600 | Section title |
| `h3` | 22 / 30 | 600 | Card title |
| `body-lg` | 18 / 28 | 400 | Intros, documents |
| `body` | 15 / 24 | 400 | Interface text |
| `body-sm` | 13 / 20 | 400 | Secondary text |
| `label` | 12 / 16 | 600 | Chips, badges, labels |
| `mono` | 13 / 20 | 400 | Data |
| `slide-title` | 60 / 66 | 700 | Slide title (1920x1080) |
| `slide-body` | 30 / 40 | 400 | Slide text, never below 24px |

Emphasis by weight or colour, never by a new size. Sentence case everywhere except the wordmark.

## Shape and space

- **Pills** are the signature shape: chips, badges and every timeline bar (`radius-pill`).
- Cards: `radius-md` (10px) in the interface, `radius-lg` (16px) on slides, a 1px border, no shadow. Shadows only for popovers and dialogs.
- Spacing on a 4px base, from `space-1` (4px) to `space-10` (64px).

## Words

- **English** for the platform, the code and the documentation.
- **Architecture terms are proper nouns**, never paraphrased: Session, Subject, Practitioner, Technician, Superadmin, Room, Node, Workstation, Workspace, Recording, Harmonizer, Job, SEM, Pipeline, Checklist, SEMANTIC Engine, Review, Correction, Export, Dataset.
- **sêma and sêmata are invariable** and lower case, with the circumflex.
- Define a term the first time it appears.
- The system proposes, the Practitioner validates. Never write that the system "diagnoses" or "understands".

## Using it

```html
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="semantic.css">

<body class="sm-root">
  <button class="sm-btn sm-btn--primary">Accept</button>
  <span class="sm-badge sm-badge--warning">To review</span>
  <span class="sm-id" style="background:var(--actor-subject-tint)">
    <i style="background:var(--actor-subject)"></i>Subject
  </span>
</body>
```

Set `data-theme="dark"` on `<html>` to force the dark theme; without it, the system setting decides.

## License

Proposed: the tokens, CSS and this documentation under CC BY 4.0, like the rest of the project documentation. The name SEMANTIC and the logo are not covered by that license; a name and logo use policy is still to be defined.
