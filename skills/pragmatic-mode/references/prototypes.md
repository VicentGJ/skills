# Flow board

A ready-made page that shows each variant as its own band of screens and lets
the user click through it. You supply screenshots and one data file. Do not
edit or restyle the page.

1. Copy `assets/flow-board/` from this skill's folder to a temporary folder
   outside the repository.
2. Capture each variant's screens into that folder, all at one viewport size.
   Capture only the screens where the variants differ or a decision shows, in
   the order the user meets them. While on each screen, read the bounding box
   of every control that leads to another captured screen.
3. Write `flows.js` next to `index.html`:

   ```js
   window.FLOWS = {
     title: "Invite teammates",
     viewport: [1280, 800],
     proposals: [
       { name: "Modal", pitch: "One dialog over the list. You stay in context.", screens: [
         { id: "list", name: "Members list", img: "a-list.png", actions: [
           { do: "Click Invite people", to: "modal", at: [1115, 36, 121, 39] }] },
         { id: "modal", name: "Invite dialog", img: "a-modal.png", actions: [
           { do: "Send the invite", to: "done", at: [845, 496, 109, 39] },
           { do: "Cancel", to: "list", at: [755, 496, 80, 39] }] },
         { id: "done", name: "Invite pending", img: "a-done.png" }
       ] }
     ]
   }
   ```

   - The page letters the proposals in order, however many there are.
   - `pitch` is the tradeoff that sets the variant apart, in one or two
     sentences.
   - `viewport` is the capture size in CSS pixels. A screen captured at another
     size sets its own `viewport`.
   - `actions` lists the main path first. `to` is a screen `id` in the same
     proposal. The last screen has no actions.
   - `at` is `[x, y, width, height]` in CSS pixels from the top left of the
     screenshot. Omit it for a key press, a gesture, or an automatic change.
4. Open the page once and check that every image loads and the main path of
   each variant reaches its end. Then open it for the user, or give its full
   path when you cannot, and name each variant with its tradeoff in the chat.

The board plays stills. When the motion itself is the choice, such as an
animation or a drag, also attach a short recording or give the user the
running prototype.
