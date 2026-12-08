# blank.md

Markdown in, slides out. One page reads one markdown file and shares it live.

## FEATURES

- [x] Slides from a markdown file (layouts picked by the content, diagrams, code, themes)
- [x] Source editor beside the slide, overview, light and dark schemes
- [x] Save as `.md`, standalone `.html` or `.pdf`
- [x] One channel per deck (slide, scheme, text, pointers), always on

The guide is the default deck: `index.md`, at https://blank.md.

## IDEAS

- Plugins (à la sli.dev, or pi.dev)
- Version control (local save, GitHub/GitLab commit integration)
- AI features (autocomplete, rework, grammar check)
- 1+ Dictate, AI autocomplete, AI rework, spell check and grammar check, VSCode
- 2+ Editable, searchable, collapsible outline, scrollspy, extended markdown syntax (callouts, tabs, details, etc), auto-slide split or frontmatter, advanced theme features (components, animation, drawing), slidev plugins
- 3+ room.sh like features (chat, video, audio, whiteboard)
- 4+ History switch, Branches, Diff viewer, Diff line indicator, or FileSystem API for local file and inline version control in a single self-contained file or CRDT based version control.

## NOTE

- The project is meant to stay minimal and focused on writing, on a single md file.
- The code is meant to stay on a single file, with no build step, and no/few dependencies.
- Run: `python3 -m http.server`, then `index.html` opens `index.md` and `index.html?name` opens `name.md`.

## INSPIRATION

- https://sli.dev/
- https://pi.dev/
- https://v0.app/
- https://figma.com/slides/
- https://observablehq.com/platform/notebooks
- https://tiptap.dev/
- https://diffs.com/
- https://shiki.style/
- https://code.storage/docs/
- https://tldraw.com/
- https://hashify.me/
- https://room.sh/
- https://gether.md/
- https://slatemd.app/
- https://md4x.unjs.io/
- https://json.pub/
- https://github.com/badlogic/jot

## COLLABORATION

- CHANNEL: JSON over the relay, one topic per deck address, last text wins (CRDT: yjs, an idea)
- SERVER: cloudflare DO, socket hibernate, TURN / STUN, no storage
- SECURITY: password or webauthn + PRF, stored in documents
