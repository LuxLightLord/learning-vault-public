# Plan: reopen a chat in the role it last switched to — APPROVED & IMPLEMENTED 2026-11-28

## Overview (read this)
- **Bug:** pressing **Drilla** (or **Till tentan**) switches the *same saved chat* to a new pi session of another role (Driller / Grader). When the chat is reopened (reload, reconnect, server restart, picking it in the chat list), `ws.ts › resume()` loads the role the chat was **created** with (`meta.agent` = Teacher) but the **latest** session file (the Driller's). So the Teacher's prompt and tools run on top of the drill context, and the web app hides the drill bar because the agent isn't the Driller. That's why the drill looks like it "ended".
- **Fix (decided: read from the transcript):** on resume, use the role of the **last `started` event that isn't a resume** in the chat's saved events. These events are already logged on every switch, so **existing chats are fixed too**. If no such event exists (a manual chat whose first prompt came after `started`), fall back to `meta.agent` as today.
- **Effect:** a reopened drill continues as the Driller. The drill bar (level selector, Nästa uppgift, Tillbaka till Teachern) comes back, because it's found from the last `start_drill` after the last divider. An interrupted card shows as aborted, as today. Press **Nästa uppgift** to go on. A reopened tenta check continues as the Grader.
- **Size:** one server file (`server/src/ws.ts`), about 15 lines. No DB, protocol, web or vault changes.
- **Honest notes:**
  1. In an already affected chat, anything you wrote to the "Teacher" after the interruption ran in the Driller's session. After the fix, that chat reopens as the Driller with those messages in its context. That's harmless, but the Driller will see them.
  2. **Out of scope:** the chat list still shows and filters by the role the chat *started* with (Teacher). Say so if you want the list to show the current role instead.

---

## Details

### `E:\Learning\Engine\server\src\ws.ts`
1. A new helper next to `isInterrupted`:
   ```ts
   /** The chat's current role: the last non-resumed `started` event (role switches log one), else the start role. */
   function currentRole(events: ChatEvent[], startRole: string): string {
   	for (let i = events.length - 1; i >= 0; i--) {
   		const ev = events[i];
   		if (ev.kind === "server" && ev.msg.type === "started" && !ev.msg.resumed) return ev.msg.agent;
   	}
   	return startRole;
   }
   ```
   - Resumed `started` events are skipped, because already affected chats have wrong ones (`Teacher` logged on resume).
2. In `resume()`:
   - `const role = currentRole(chat.events, chat.meta.agent);`
   - `loadAgent(role)` instead of `loadAgent(chat.meta.agent)`. Use `role` in the two error texts / the fallback comparison (`fallbackAgent === role ? "Extractor" : fallbackAgent`) too.
   - The rest stays as is: the latest session file, history, `interrupted`.

### Web (no change, just checked)
- `useEngine.ts`: a resumed `started` with agent Driller doesn't set the remembered "wanted agent" (already excluded), so New chat / reload behave as today.
- `App.tsx`: the drill bar shows when `agent === Driller`, using `currentDrill(items)` (the last OK `start_drill` after the last divider in the replayed history), so it reappears.

### Verification
- `npm run typecheck` in `E:\Learning\Engine`.
- By hand: Teacher chat → item done → **Drilla** → reload the page during or after a card. Expected: the header shows Driller, the drill bar is back, and **Nästa uppgift** gives a new card at the chosen level. **Tillbaka till Teachern** still works. Then reload again: Teacher.
- Reopen an existing affected chat (for example `.sessions/chats/1e66bfb3-…`). Expected: it reopens as the Driller.
- Reopen a plain Teacher chat and a manual Extractor chat. Expected: unchanged.
