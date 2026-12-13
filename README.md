# Between Us complete three-act experience

A two-person networked game poem by Jiaming and Sam. The complete local build moves through an interpreted conversation, cooperative recovery of the original signal, and a final conversation where the participants' own words arrive unchanged.

- **Demo video (59 s):** [media/Project1_Between_Us.mp4](media/Project1_Between_Us.mp4)

## Video note

Between Us is a two-person networked game poem made with Sam. Two players join one room from their own devices. In Act I, a small local AI model quietly rewrites what each person says. In Act II, they discover the real messages and guide each other with hand-tracked lights to recover them. In Act III, their own words finally arrive unchanged. I used p5.js, Node.js with Express and Socket.io, ml5.js handPose for hand input, and Ollama for the local model. Next, I would make Act II clearer for first-time players and test it with more pairs on different networks.

## What we did

Between Us is a joint project by Jiaming Xu and Sam. We developed the idea and the proposal together and discussed every act along the way. I did most of the development: this tested version adds hand input, a new Act II (the Filter Room), HTTPS for camera access, fixes to Act III and a same-language rewrite in Act I.

The piece asks what happens to a conversation when an interface stands between two people. In Act I a small local AI model quietly rewrites what each person says. In Act II the players discover the real messages and guide each other with their hands to recover them. In Act III their own words finally arrive unchanged.

## Start

On Windows, extract the package to a new folder and close any previous server using port 3000. Double-click **START_PROJECT1.cmd** with Node.js 24 installed. The first run installs the pinned dependencies. Keep the command window open. Alternatively run `npm ci` followed by `npm start`.

In the launcher, choose the room's Act I mode and an installed Ollama model under Connection settings. The host computer runs Node and Ollama. Other devices open their player invitation in a browser. LAN invitations use the current detected address, and the room code joins an existing free place. Each room has two seats.

## Three acts

**I A conversation.** Both people supply their own words. Each person sees their own original messages and their partner's delivered messages. The selected Ollama model interprets messages in Ollama mode. Direct and Prepared modes remain available. After two messages each, both choose Continue together.

**II Between the words.** The room reveals the real original/delivered pairs. Player 2 holds a listening circle and guides Player 1 through the right passage after an original-signal request and consent. The roles swap for the second passage. Both people recover their key fragment, bring them together at the doorway, and independently choose to continue. The symbol echo is an explicit deterministic game rule. See docs/ACT2_设计与试玩说明.md for the controls.

**III The words are yours.** Player 1 offers the shared key. Player 2 can accept or ask for more time, and the shell opens only on their acceptance. The scene warms into an unrestricted text conversation. Chinese, English, emoji, spacing, and line breaks are delivered exactly as entered. The final conversation uses a direct server path independent of the Act I model. Both can type and send concurrently. There is no required message count or countdown for this conversation. Either person may propose closing, and both must confirm. Sending another message cancels a pending closing request. The ending shows their actual final words and allows reading the conversation again.

## Continuity and limits

Both scene transitions use one room, the same identities, retained transcript, and a two-client loading barrier. Refresh restores the current act while the server remains running. Act III also keeps a local draft and a pending message ID to avoid duplicate messages after retrying. Disconnect pauses paired actions and cancels an unfinished closing request.

Each final-act message supports up to 2000 JavaScript string characters. The room retains the latest 500 final-act messages without imposing an ending. Rooms and delivered messages are in memory and clear when the host server restarts. A local draft alone cannot restore a closed server room.

Optional hand input uses the existing pinned ml5 adapter. Camera access needs localhost or HTTPS. The floor also supports pointer, touch, arrow keys, and WASD. Physical camera and campus-network checks still need the intended devices.

Read **先读我.md** to start, **docs/ACT3_交流与完整流程.md** for the final-act interaction, **docs/SCENE_INTEGRATION.md** for code navigation, and **docs/VERIFICATION.md** for evidence and practical limits.

```text
npm run check
npm test
```

## Dependencies

| Needed for | Dependency |
|---|---|
| Server | Node.js 22 or newer (see `.node-version`); npm packages `express` 5.3.0, `socket.io` 4.8.4, `deepl-node` (installed by `npm ci`) |
| Act I interpretation (optional) | [Ollama](https://ollama.com/download) with a small model, set up by `SETUP_OLLAMA.cmd`; Direct and Prepared modes work without it |
| Translation (optional) | A DeepL API key in `.env` as `DEEPL_API_KEY` (see `.env.example`); never sent to the browser |
| Drawing | p5.js (included in `public/vendor/p5/`) |
| Hand input (optional) | ml5.js handPose, loaded from unpkg when the hand option is used; needs a camera and localhost or HTTPS |
| Asset export (optional) | Python 3 for `tools/build-assets.py` |

## File index

| Path | What it is |
|---|---|
| `README.md` | This file |
| `先读我.md` | Start guide in Chinese |
| `.env.example`, `.node-version`, `.gitignore` | Example settings, required Node version, ignored files |
| `package.json`, `package-lock.json` | Node project and pinned dependencies |
| `START_PROJECT1.cmd` | Windows one-click start (installs dependencies on first run) |
| `SETUP_OLLAMA.cmd` | Installs the local model for Act I |
| `UPLOAD_TO_GITHUB.cmd` | Helper I used to push this folder to GitHub |
| `server.cjs` | Main server: rooms, two seats per room, Socket.io events, act transitions |
| `lib/journey.cjs` | Keeps the act order and the shared room state across acts |
| `lib/interpreter.cjs` | Act I: sends messages to the selected Ollama model with the prompts in `prompts/` |
| `lib/translate.cjs` | Optional DeepL translation from Chinese to English |
| `lib/act2.cjs` | Act II rules: the Filter Room rounds, consent and fragment recovery |
| `lib/act3.cjs` | Act III: unrestricted final conversation, closing votes, message history |
| `prompts/abstract.txt`, `abstract-en.txt`, `abstract-zh.txt` | Instructions for the Act I model |
| `public/index.html`, `app.js`, `style.css`, `studio.css`, `studio.js` | Launcher: create or join a room, connection settings |
| `public/aim.html`, `aim.js` | Act I chat window in an old instant-messenger style |
| `public/chat.html`, `experience.js`, `journey.css`, `complete.css` | The player page that loads each act |
| `public/acts/manifest.json` | List and order of the three acts |
| `public/acts/act2.mjs`, `act2.css`, `act2-filter.css`, `act2-layout.json` | Act II scene |
| `public/acts/act3.mjs`, `act3.css` | Act III scene |
| `public/acts/aim-shell.mjs`, `aim-theme.css` | Shared window frames and taskbar for Acts II and III |
| `public/scene.js` | p5 room, person and detachable shell drawn from shared vector shapes |
| `public/gesture.js` | Hand tracking with ml5 handPose |
| `public/hand-test.html` | Page to test the camera and hand input |
| `public/dual.html` | Shows both players' views side by side for testing |
| `public/assets.html`, `public/assets/` | Shared design tokens, dialogue, icon and SVG shapes (room, person, robot shell, furniture) |
| `public/vendor/p5/` | p5.js and its licence |
| `test/*.test.cjs` | Automated tests for the server, acts and interpreter (`npm test`) |
| `tools/start.cjs`, `dev.cjs`, `doctor.cjs` | Start script, development server and setup check |
| `tools/build-assets.py` | Exports the shared vector shapes |
| `docs/ACT2_设计与试玩说明.md`, `docs/ACT3_交流与完整流程.md` | Design and play notes for Acts II and III (Chinese) |
| `docs/SCENE_INTEGRATION.md`, `VERIFICATION.md`, `SOURCES.md`, `ASSET_REUSE.md`, `ASSET_MANIFEST.json` | Code navigation, test evidence and limits, sources, and reused assets |
| `docs/Project1-Proposal-revised.docx` | Our revised project proposal |
| `docs/blogs/CT1_Week05.pdf` – `CT1_Week07.pdf` | My Creative Technologies 1 blog posts written during Project 1 |
| `media/Project1_Between_Us.mp4` | 59-second demo video of all three acts |
| `media/video_note.txt` | The ~100-word note that goes with the video |

## Use of AI

The concept, the three-act structure and the decisions about what each act should make people feel came from Sam and me, after several discussions with Boyd. AI is part of the work itself: in Act I a small local model (through Ollama) rewrites the players' messages, which is the subject of the piece. Separately, I used Claude (Anthropic) to help write and debug the code, the tests and the documentation, and to edit my English. I tested every act on real devices and decided what to keep.
