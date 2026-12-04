# Taste: the user's rules (the wheel)

Every line here is something the user said or corrected on a real site. Quotes are their words. When a new
correction comes in, add it under the right heading with the project and date, and say why it matters.

## Process

- **No design boards.** Never present your own design options as Artifact design canvases or mockup boards. Build the
  chosen look in the real code with real assets, show real screenshots, and let git be the rollback. ("do not do the
  boards like that, they are bad ... never use those design boards again", 8x.tweets, 2026-09-28)
- **Ten references on one page is how a direction gets chosen.** When nothing is pinned, show ten numbered hero
  references at full size on one page in the pane and let them pick ("i like this way of showing make it a default
  for the mahoraga skill to show 10 references like this", 8x.careers + Playmakers, 2026-10-03). Two concept
  references offered on their own were both turned down ("dont like both show me 10 refernce hero screens in one
  page"), and references are opened in the pane, never only described ("show me them in the browser pane").
- **Research where they can see it.** Browse references in the browser pane, not in a headless agent. ("could u
  research in the browser pane so i can also see?", careNext, 2026-10-02)
- **A redesign is a rework, not a reskin; the UI explains the product, not text.** A new look over the old screens
  got "in the ui u only reskined it, i would prefer an entire redesign and rework, theres a lot of text jargon ... let
  the ui explain the product not the text" (8x Outreach lilac glass, 2026-10-29). Their standing rules for product UI:
  build the interface, not an explanation of it. No instructional prose ("To get started", "Here you can", "Use this
  section to", "Simply click"), no captions explaining each card, no redundant helper text, no marketing copy, no giant
  descriptive headings. Text only for navigation, labels, status, errors, confirmation, important context and
  accessibility. Prefer icons with tooltips, tabs, cards and controls whose purpose is obvious, inline validation,
  progressive disclosure. Before any explanatory line ask: can layout, hierarchy, affordance, iconography or
  interaction say it? If yes, cut it. It should feel like a shipped product for an experienced user.
- **Motion and feedback everywhere in app UI:** smooth transitions between tabs, lazy loading with skeletons, and a
  pending state on every button that does work (same message). Hero graphics stay in proportion; a hero that eats
  half the dashboard got "a bit too big".
- **The logo wears the theme, and a rebuild checks every page for holes.** A black "8x" tile left over from the old
  shell sat in a lilac glass top bar, and a campaign Stats page left a single half-width card with the right half
  empty: "the logo not in theme, wasted space here" (8x Outreach lilac glass, 2026-10-29). Restyle the mark into the
  new look, and audit every route (not just the dashboard) for half-empty rows before showing.
- **A new pick never silently drops an element they already approved.** Moving to a new reference (Equa's labelled sidebar) removed the lilac glass top bar they had picked and liked: "why did u remove the lilac nav bar i didn't ask for that removal? or could u do the similar bleeding effects in the sidebar? and could make a clean and smooth side bar open closiing?" (8x Outreach brand pass, 2026-10-30). Carry approved signatures into the new layout (here: the sidebar as glass on the aura, the lilac bleeding through, a lilac glass pill for the current page, tucking to icons with a peek and the grid column animating), and name anything that must go before building, not after.
- **Copy the reference's chrome, not just its cards; a bleed flows.** "u see how it slightly connects to the dashboard like bleeding into it ... no need weird search thing ... look at how clean thiss is without the search and account stuff being in a different row, see how its an actual globe" (8x Outreach, Sendsly, 2026-10-30): one glass window, one row (logo, menu, bell, avatar; search on a shortcut, account in the avatar menu), the current tab joined to the page by a neck in the page's colour, and a real globe image where the reference has one, not a dot map. A first neck as a straight 8px bar was "really thin and straighting instead of flowing into it": make it flare at both ends (elliptical bites from its sides, behind the tab), so it reads as liquid.
- **Never hand the research and the pick to a background agent.** A background agent has no pane the user can watch,
  so it skips the research and picks a direction itself. Do the research and the ten-reference page yourself, in the
  pane, then delegate only the build of the picked reference. A redesign handed whole to an agent came back built
  ("Sheet") and got "where is the research pannel?" (8x Outreach dashboard, 2026-10-29).
- **Their link is the direction.** When they answer a direction question with a reference ("i love this"), build that
  reference's world faithfully; it beats anything rolled or proposed. (AIVENT for 8x.tweets, VitAI for careNext)
- **A pinned reference is matched in composition and proportion, not just palette.** Measure its hero height,
  headline size, rails, section order and spacing at the target width and build to those numbers; drop your own
  habits (a giant hero, another project's signature motion). ("looks bad doesnt look like the selected design at
  all...", 8x.careers + Playmakers on Stackly, 2026-10-04: the first pass had an 84px headline in an 80svh hero, selfie
  frames as the collage and careNext's receding hero; the rebuild at Stackly's measured 48px, compact hero and
  posed black-and-white photography landed.)
- **Never compose a new landing from your own taste first.** With nothing pinned, the ten-reference page comes
  before any build, even on a rush ("asap"). Two self-composed passes of the comment desk (warm photography with a
  serif, then the platform's own hero with a prompt bar and floating cards) were called "looks like ai slop" (8x
  Comment Desk, 2026-10-04); the user then pinned SphereAI and the faithful rebuild replaced both. A pinned reference
  for a marketing page outranks the platform-theme rule below; the product screens keep the platform theme.
- **A moodboard pins the look, not the layout.** A brand board (colour, type, photo rules, a graphic) tells you how things look, not how the page is built. Still run the ten-reference page for the layout, inside the board's world. A first pass that applied the 8x visual-system board to a stock layout (hero, bento, stats, rules list, footer) got "the idea is right but the entire layout is wayy to simple and lame rn, mahoraga research" (8x ecosystem site, 2026-10-10).
- **"Love N" is not always a pin.** Liking a reference can be just liking it. When the same message also names other
  sources (designers to study, a material like liquid glass) and asks for something unique, ask or treat it as one
  input among several, not the layout to copy. ("dont pin the first one its just something i liked thats it, doesnt
  mean anything", 8x X + LinkedIn POC, 2026-10-09)
- **Designers to study are references, not a brief for your own concept.** When the user names designers ("get more
  transitions and animations ... from <profiles>") and a material ("true liquid glass"), put their actual shots (and
  the material's best examples) on the ten-reference page and let them pick; do not invent a concept from them. A
  self-made concept (a WebGL glass 8 over a feed of posts, dark, light type) got "not a fan of this at all ... the
  whole direction" (8x X + LinkedIn POC, 2026-10-09).
- **"More of N"** means: open that reference's own screens (every attachment on the shot) first, then ten more in its
  family, on one page. The pick that follows is the pinned reference.
- **Measure the reference, fit to it.** Cross-sections, colors at offsets, falloffs; then fit parameters and compare
  side by side before showing. The user judges by eye and flags anything not physically plausible: "static, should
  be flowing", "too thin and sharp, not like liquid", "too much smoke, unnatural", rim lines, neon outlines,
  floating shelves. (huly hero recreation, 2026-09-26)
- **Send the reference image to Gemini** instead of describing it. ("its simple bro yk u can send the reference image
  to gemini..", 2026-09-28)
- **An object's motion must flow the way the reference's does.** Study the reference's frames for the motion's shape
  before generating anything: Alex Bender's coin rolls forward round a hoop without ever stopping or reversing. A
  Veo take that spun the coin in place and flipped it read as "the coin doesnt flow.. properly" (8x POC brand hero,
  2026-10-09). When the motion is the point (rolling, orbiting, scroll-driven), build the object in real 3D
  (three.js, physical glass with transmission) so it moves continuously at 60fps and obeys physics.
- **Generated video only where nothing must line up with page geometry**; make light follow real outlines in code.
  Motion must cover the whole form; animate the material itself, not a glint travelling over it. ("just a random
  glowing ball now, before thing was better", silk 8 loop, 2026-09-30)
- **Fix a flaw without changing the look they already approved.**
- **Keep them posted.** Short status lines while working; they get uneasy after long silent stretches.
- **A board is evidence, not the answer, and their circled picks lead.** Expand a team moodboard into a system
  rather than copying it ("expand on it, the mood board is not the final answer"), but grow it from the picks they
  point at; never write off a pick in your own notes. A "drop the colourful gradient cards" note was answered with
  those exact cards circled: "lean more into this slightly color full glassmorphic/liquid glass". Board tiles are
  pictures; no notes tile unless asked ("no need any notes"). (8x brand moodboard, 2026-10-08)
- **A product is not a brand exercise.** Don't carry a moodboard's identity idea (a slogan concept, a "grey world"
  rule, a photo-and-glass gimmick) onto a product's landing and app screens. A product POC still goes through the
  full loop: research in the pane, the ten-reference page, their pick, then a build that is premium and unique on its
  own terms. ("dont go at it as a brand kinda thing u are free to use the full mahoraga cycle and make it as periumum
  and unique as possible from scratch", 8x X + LinkedIn POC, 2026-10-09)
- **Audit every section before showing it, at their pane's size, after the entrances have played.** Shoot each
  section (not just the hero) and look for: a word cut off at an edge (a static footer wordmark), a word left alone on
  a line, a label crossing a graphic (a gauge's caption over its arc), an empty band inside a card, a box left behind
  a cut-out, a row clipped at the page padding instead of running to the window edge, a placeholder mark. ("many other
  sections are broken why can't u put some care into it", 8x X + LinkedIn POC, 2026-10-09) Read their pane's size
  with `innerWidth`/`innerHeight` in the pane and audit there.
- **A port into an existing app looks exactly like the approved original; the host's legacy never leaks in.** When
  an approved page moves into an older codebase, the host's globals (a base layer that sets its face and weight on
  every heading, press-to-shrink on links, its scrollbars and page ground) and its older libraries (framer-motion 12
  against the original's motion 14 mapped the hero's scroll timeline differently and left a label over the brand
  strip) are the bugs. Run the original's exact library versions, undo the host's globals for the ported page only
  (in the right cascade layer so the page's own utilities still win), then diff computed styles element by element
  against the original at the same scroll stops in both themes and on a phone until only font naming differs.
  Delete what the port replaced: the old components, the CSS only they used, the tests that pinned them. ("why are u
  messing it up, i told u to override all of linkedin stuff ... remove any legacy stuff", 8x-linkedin landing,
  2026-10-10)
- **No pick, no build.** On Hemanya's Figma portfolio the ten references sat in Chrome for about 20 minutes with no answer, so a full build went ahead on my own lean (1+3), and drew "no wait i haven't seen the references" (2026-11-12). Waiting for the pick is not blocking: while it is out, cut the client's assets, set up the file or repo and the tokens, and post the numbered sheet in the thread as an image so they can choose from their phone. Build the direction only after they name a number.
- **References go in the browser pane, never their Chrome.** Even when a brief says "use Nikky's real Chrome", the ten-reference page opens in the app's browser pane: "not in my chrome open in the browser pane please" (Hemanya portfolio, 2026-11-12). Their Chrome is for signed-in tools (Figma and the like), not for showing references.
- **Python for scripts**, not PowerShell or curl pipelines.

- **A move between pages holds until the new page is finished.** Switching between two WebGL heroes showed a black frame, an empty background, then the person, then the tiles: "can u do a cleaner transition" (8x purple, 2026-11-08). Preload the other page's assets, hold the old page in a view transition until the new scene has drawn (draw that frame directly: no animation frames run during the hold), crossfade the picture, and let words leave before new words arrive so two sets of text never overlap.

## Look

- **"Monochrome" is the interface's palette, never the people.** Asked for "purple and monochrome", Glue's rebuild turned every face and portrait black and white. The answer was "images should be colorerds" (Hemanya's Glue, People first, 2026-12-01). Keep the chrome in ink, greys and one accent, and show photos of people in full colour. In the same round, a redesign that moved the agent's input into a sidebar card was corrected back: "the ask glue should stil be like the floating pill in the middle". An approved agent input (a floating pill) survives a new layout, and a sidebar always folds to an icon rail in place.

- **An app's home screen is the way in, not a dashboard.** A ready page with two header buttons, an embedded
  terminal and a six-row details card was "this page looks dumb no need all of this keep it clean" (8x Desktops,
  2026-10-22). One big picture tile per tool that opens it, and the few facts worth knowing in one quiet line (with
  click-to-copy where it helps); no facts card restating what the header already says.

- **Premium is restraint; count the effects.** Each piece of the POC landing was copied from the pinned crypto shot
  or asked for on its own (soft sparkles, glows, gauge and ring widgets, floating 3D app tiles, a rippling video field,
  rings in the passage shader, a marquee). Stacked on one page they read as "gimicish and cheap simple design.. not
  luxry preimum" (8x X + LinkedIn POC, 2026-10-09). Luxury comes from fewer, bigger moves: a typeface with character,
  real photography or one considered object, generous space, quiet motion. When the user doubts that a direction is
  premium, put ten premium references on one page (light editorial, cinematic, gallery-minimal, members club, private
  bank, one precious object) rather than polishing the old direction.
- **A hero carries one picture and one line.** Copying everything a reference's hero holds (Curiosity Lab's hairline
  grid, two great circles, a project card, a side note, palette squares) on top of a giant word and a figure of light
  was "not a fan of the hero section btw, a bit too much it is" (8x POC on Curiosity + Velora, 2026-10-09). Keep the
  picture, the word and one line with one button; move the rest into the sections below.
- **No people in the hero.** A figure of light and then an editorial portrait were both turned down: "i dont think we
  want any people in the hero section, can it be any iluustrations or animations or video loops?" (8x POC,
  2026-10-09). Open on a quiet video loop of the page's world with nobody in it (a grassy hill under a deep sky, a
  sea of clouds at sunrise), framed in a panel beside the headline, and let the card at its edge carry the product
  without a face (a campaign's reach, an offer).
- **"Double down on N" means the whole page in N's world, not just its hero.** After a mix of two references (Velora's
  members club + Curiosity Lab's daylight) and three heroes, the user re-pinned Velora: "actually double down on this,
  with silk in the background". Swapping only the hero and keeping the daylight sections below drew "i said double
  down on this members club, why are u still using the dreamlike.." (8x POC, 2026-10-09). Rebuild every section in
  the re-pinned reference's language (one black ground, centred lines with one gold word, tall black-and-white
  cards, smoked and gold pills, hairlines), drop the other reference entirely, and keep the earlier iteration on its
  own route for showing.
- **Silk is a house favourite for a hero field, and it must visibly move.** Lilac silk carried 8x.tweets; here black
  satin with one cool silver sheen, flipped so the bright band sweeps behind the cards and the headline sits on the
  dark. Six Veo takes locked to the still (first frame = last frame), with two prompts, all crumpled the cloth mid-loop
  and snapped back. A WebGL shader breathing the still drew "i dont think the background hero section is moving..":
  its swell moved the folds a few pixels a second, and the browser pane ran requestAnimationFrame at about 1fps, so
  anything drawn per frame in script looked frozen there. Use real footage: a free Veo take (no last frame), its end
  crossfaded into its start, then `hero_loop.py` (2x, AV1 + H.264, phone cut). Video keeps playing where script
  animation is throttled. (8x POC, 2026-10-09)
- **Motion that stands out is studied, not invented.** "we need like some amazing transitions between sections or
  like really good animations from somewhere so it kinda standsout", then "really study the transitions and
  animations from other websites yeah? awwards winning other animations from dribble or other well known websites"
  (8x POC, 2026-10-09). Record six or so winners and product sites scrolling (`scripts/scroll_frames.py`), show the
  study board, and give each section one of their moves (`references/motion.md` 7b).
- **A landing that feels short is missing the category's sections.** "the landing page is a bit too short, u can
  find more sections from the competetiors pages as well": run `scripts/sections.py` over the category's leaders and
  add the sections they share (a manifesto, both sides, the process, the trust story, an FAQ), with only the
  product's own facts in them. (8x POC, 2026-10-09)
- **Background silk moves slowly.** A Veo silk take slowed 2x was "moving too fast"; a quarter of Veo's speed
  (`hero_loop.py --slow 4`) reads as calm. (8x POC, 2026-10-09)
- **A light mode is the same page turned over, not a new one** ("do a light mode as well"): tokens for the ground,
  its text and the filled pill; the accent darkened until it keeps 4.5:1 on the light ground (Velora's gold became
  #8A6A2A on ivory); its own silk; the product window stays dark like a device on linen; the switch opens as a
  circle from the button. (8x POC, 2026-10-09)
- **Show the product as its real, full dashboard: the user's own 8x.tweets landing mock is the bar.** A bar chart in
  a white SaaS window drew "why are we underselling with some cheap dashboard here"; a sparse "statement" version (one
  big serif figure, two hairlines, three post rows) then drew "this isn't a good mock ui" (8x POC, 2026-10-09/10).
  What lands is 8x.tweets' own `x-marketplace/src/components/landing/Desk.tsx`, redrawn at the app's proportions (90em
  = a 1440px app, so it scales from its own width): a rail with icons and counts, a greeting banner over the page's
  own material (its silk) with facts, actions and four glass stat tiles with sparklines, a numbered to-do list with
  pill actions, one smooth chart with a callout on the peak, a money donut, running campaigns with cover photos and
  network chips. Set it on a stage of the page's material, cropped at the bottom like a screenshot, with a real post
  and a payout toast floating off its edges at their own depths. It follows the page's theme. (`8x-poc` lux/desk.tsx)
- **Graphs are smooth.** "we dont want the graphs to be sharp..": draw lines as monotone cubic curves (they never
  overshoot, so a quiet week stays at zero), give the data a rounded rise and fall instead of spikes, round the line
  ends, and lay a soft gradient fill under each line; sparklines too.
- **Step pictures are the product living through the step, never monochrome objects.** Black-and-white object photos
  (an envelope, a microphone, a vault) for "how it works" drew "can this be some sort of ui mockup with live things
  happening or like nice visual image instead of this monochrome bs" (8x POC, 2026-10-10). Each step's picture is a
  real screen of that step acting itself out in a loop while on screen (the brief typing, creators being checked, a
  draft approved, the fee released), on the page's material in a jewel tone per step, flowing, softened (a baked blur,
  lower contrast: the sharp version was "too prominent"). (`8x-poc` lux/live.tsx)
- **One face, taken from the user's own products.** "i dont like the font, use one font from 8x.business or twitter":
  read the live sites' computed fonts (8x.business is Inter, 8x.tweets is Geist) and set the whole page in one of them;
  Geist Light for display matched the quiet luxury direction. No display serif beside it. (8x POC, 2026-10-10)
- **Light mode is very light blue, never cream or gold.** "i told u i dont like cream/gold in the light mode for the
  hue u can maybe use vvv light blue": ground #F3F7FC, blue-black ink #0E1726, and the brand's own blue for accents and
  the filled pill (8x.business's #2F55E0, measured off its live site); light-mode silk recoloured to sky blue (keep the
  approved motion: desaturate, then tint per channel with ffmpeg). (8x POC, 2026-10-10) Very light still has to read
  as blue: a tint of r×0.88 g×0.97 b+12 under the 50% veil came out grey-white ("the main background silk doesnt seem
  like light blue it seems white"); r×0.74 g×0.88 b+22 (`silk-azure`) reads as light blue. Judge a tint on a frame
  under its veil, side by side with the others, before encoding, and check the video's edge rows: a take's few black
  rows vanish on a dark theme and show as grey lines on a light one.
- **A live mock never holds room for what arrives later.** An invisible "Your rate per post" row waiting for the
  scene's last beat left each account half empty: "empty space" (8x POC connect scene, 2026-10-10). Late details
  join a line that is already there (the follower line gains "· $525 a post") or the mock is laid out for its first
  state, never a blank band kept at opacity 0.
- **A card's picture shows its label.** A colour card labelled "Founders" that cropped an empty office chair out of
  its room "dont make sense". When a card is a window onto a wider photo, compose that photo so the part the card
  crops is the subject (a founder's desk: laptop, lamp, a sketched plan) and the part behind the room's words is calm.
- **Background silk stays quiet and keeps flowing.** "the background silk is too noticeable": a veil of the ground
  over it (62% by night, 50% by day). "keep the background flowing here as well": every silk field on the page is the
  loop, not a still. (8x POC, 2026-10-10)
- **Nothing decorative is cut off by a section edge.** A halo larger than its section showed a hard horizontal cut
  ("cut off"); fade it out toward the section's top and bottom with a mask on a full-section wrapper. (8x POC)
- **The brand's real logo, everywhere, never a drawn stand-in.** Find the actual mark (the product's `icon.svg`,
  brand SVGs, a logo PNG) before drawing anything, render it as a reference, and pass it to Gemini for any object that
  carries it (a 3D tile embosses exactly those letterforms). An "8" drawn as two rings on a tile and in the nav was "8
  doesnt look right like our logo" (8x X + LinkedIn POC, 2026-10-09).
- **Each section's object is its own version, as in the reference.** Where the reference shows a different
  rendering of the mark per section (PvX: teal tiles in the hero, a near-black glass app tile with a lit aqua rim in
  the toolkit and statement, the mark itself as glowing glass over falling light in the closing card), generate each
  one from a crop of that section, never reuse the hero asset, and make it a Veo loop where the reference moves. ("u
  are reusing the same 8x logo asset instead of generating a different version there see and compare properly,
  should be a video", 8x X + LinkedIn POC, 2026-10-09)
- **Light is soft and volumetric, with dust in it.** A beam is a column of haze with feathered edges (layered
  gradients under a horizontal mask, its top outside the frame), breathing slowly, with tiny soft sparkles drifting
  in it, never a hard-edged clip-path cone ("look at the light here at pvx and u just made it lame"). Copy the small
  ambient details too: PvX's pixel-sized soft sparkles in the light around the hero tiles ("like u see those little
  soft sparkles?"). A drifting background glow blob behind a statement can go when they say so ("no background glow
  here please"); the object's own light carries the section. (8x X + LinkedIn POC, 2026-10-09)
- **A reference's decorative motif can be dropped when it reads as out of place.** PvX's drawn line strands, copied
  faithfully, got "i dont like the background green lines doing something thing, it sucks and out of place do
  something else really nice video loops". The field behind a hero can be a generated loop (dark liquid rippling out
  from under the hero objects: Veo 3.1, first frame = last frame, `hero_loop.py`) as long as the layout, type and
  motion stay the reference's.

- **No coloured status dots, and panels never bring their own palette.** Glowing blue/amber/green dots for status and per-person colour dots read as "very ai"; a blue-to-pink glass panel copied from the pinned reference looked "mad weird" against the navy page: "make them consistent to the actual page instead the weird blue pink gradient" (8x Studio, 2026-11-15). Say status in words (a label, a tab), mark people with a plain initial, and build every panel, drawer and composer from the page's own ground with a faint lit edge and white controls. A tool panel (upload) is not a fixture in the middle of the page either: it slides in from the edge on a button, and a file dropped anywhere opens it.
- **Figures are dressed, and a moody grade is not the default.** A generated anatomical park statue (for a body map) came out nude: "why did u add a dick to the person bro lmaooo". The same pass's night-monsoon grade, copied from the pinned VOID reference, drew "i dont like the raining vibe, it could be nicer sunny blue sky" (KHULA, 2026-11-26). Put clothes (shorts and a top) in the prompt for any human figure, statue or mannequin, and look at every generated body before it goes in. A pinned reference's layout and type carry over; its weather and time of day don't have to. Lean to bright, sunny, blue-sky daylight unless they ask for night.
- **Backgrounds are never plain.** Texture, light, grain or motion on every field ("being plain would be boring"),
  made cheaply (a baked grain tile, gradients) so it costs nothing per frame.
- **A new direction rebuilds every section, not just the hero.** Pieces carried over from a rejected direction and
  only recoloured (a dark stats card, a black-and-white portrait grid, text-heavy mock windows) read as leftovers. Take
  each section from the pinned hero's own motif instead (8x: faces in glass bubbles, figures inside glass orbs, each
  step's object held in the orb). ("could be more visual, find a better way to display them feels like they were left
  overs from the previous stuff", 8x.careers + Playmakers, 2026-10-04)
- **Sibling sites get the same finish.** When two sites share a hero motif, make the second centrepiece from the
  first one's best still (same sphere, light and background; only the mark changes) instead of generating it fresh,
  and don't repeat the mark as an object beside it. ("playmakers hero section doesnt seem all that polished like the
  hero section on the 8x careers", 2026-10-04)
- **A data story is a scene, not a chart.** A grid of a thousand dots in a white box is dull even when it animates;
  tell the same numbers in the hero's world (a turning sphere of porcelain beads that thins out until five become
  faces). ("this section can be made way more interesting", Playmakers' round, 2026-10-04)
- **Bubbles are whole.** A sphere is never cut by the frame or covered by a label; leave it room and float the label
  below it. ("make them properly bubbles some feel like they are stuck with half bubble")
- **Faces in black and white come to colour on hover**, and the film they open plays in colour; make the colour twin
  from the same frame with the same tone curve so the hover reads as colour arriving, not a new photo. ("color of their
  faces when hover")
- **Real profile pictures, never initials in a circle.** An example person gets a proper portrait (generated and
  labelled as example content), and lists of people use their photos. ("put proper pfp")
- **Visuals over text.** Prefer pictures, product UI, photography, film; a section that reads as a wall of text where
  a picture could carry it is unfinished.
- **Neighbouring dark sections share one ground, and texture covers whole sections.** Two near-blacks a shade apart
  (#0b0c0e over #111214) make a visible seam, and grain laid on an inner max-width container shows as a lighter
  rectangle inside the section. Give consecutive dark sections the same colour, put grain on the section itself, and
  fade any light (a beam) in from the section's top edge so it never starts at a line. Measure row brightness across
  the join before showing it. ("softer blend here with the above section, why different shades inside this box?", 8x
  X + LinkedIn POC, 2026-10-09)
- **A product mock is a real-size screen seen through its frame, not a miniature.** Lay the app out at its own
  pixel size (17px nav, 18px titles, a chart with dotted grid and axis labels) and scale it so its left part fills the
  card while the rest runs off the edge, the way PvX's Growth Engine screenshot is cropped. One chart carries the
  story, with one callout (a face on the week a post took off); never a dashboard shrunk to fit with 9px KPI chips,
  crude blocky bars and a cramped truncated list. ("not good mock", 8x X + LinkedIn POC, 2026-10-09)
- **Mocks are pictures and fill their frames.** ("could u make the ui mocks visual?"; "dont make it look empty
  yeah?", with an empty band circled inside a browser mock, careNext 2026-10-02)
- **Show the real device.** Web products in a browser window, tablet apps on a tablet, phones only for phone apps.
  ("didn't like ... the phone mockup since it makes it look like an mobile app instead of the website", 8x.tweets
  team; "are they doing mobile apps or is it a website?", careNext)
- **No sky-and-clouds, hands holding phones, iOS status bars or lock screens** as the product picture (8x.tweets).
- **Hero and close must differ**, and two audiences (brand vs creator) each need their own pictures and order, not
  swapped words. ("the footer and the hero sections feel the same", 8x.tweets)
- **Use the space.** No empty bands in a hero stage, no holes in grids ("maintain symmtery among the boxes ... no
  empty space"), pages up to 1600px wide in apps.
- **Two-line hero headline on desktop** (8x.tweets).
- **No blurry or low-fidelity decoration** (a blurred striped sphere in empty states was removed) and no redundant
  chrome.
- **No arrows on buttons or links** in the lilac 8x.tweets world; carried as the default lean elsewhere.
- **Creator cards are full cards and still**: photo edge to edge, frosted lower part with name, stats, buttons; no
  moving people in cards; no Tinder-style portrait grids, match percentages or "brand wants you" offer cards.
  Engagement is always a number, never a percentage (x-marketplace, 2026-09-26 and 10-01).
  The name and role sit centred over the photo, each figure centred in its column ("center the names and the roles",
  8x POC, 2026-10-10).
- **Real faces when allowed.** With permission, the client's own people go in (careNext leadership and advisors);
  never use a real person as sample data.
- **Selfie frames are not photography.** Stills pulled from talking-head clips look amateur in a polished collage;
  keep them for the people's own section (their films) and generate posed black-and-white work scenes for the hero,
  never presented as the client's team.
- **Soft and light for 8x.tweets**: nothing dark, cartoonish or mascot-like; lilac glass and silk instead.
- **Objects on a light page are light.** A brand object (the comment desk's glass orb) on pale pages is pale glass
  with tinted cavities, not deep cobalt, and anything drawn on it (glyphs) turns dark to stay legible. ("lighter
  colors maybe", 8x Comment Desk, 2026-10-04)
- **Emphasis is a ring, not a glow** (8x Meets): a crisp ring marks the speaker, the selection, the raised hand.
- **Glass is liquid, not frosted.** What is behind shows through sharp and bends at the slab's lips like a lens:
  an SVG displacement map through `backdrop-filter: url(#…)` (Chromium), soften the map and add a sub-pixel pass
  so the bend has no steps, light the lips with inset highlights, and fall back to clear glass with lit lips
  elsewhere. A blur that frosts it reads wrong. ("want liquid glass not frosted glass", 8x Comment Desk,
  2026-10-04) The slab is flat: the bend lives only in a rim about 15% of its height (24px on a 160px box), so
  the middle shows the field straight; a band reaching the middle made it a lens that waved the ribbon into an S
  ("feels unatural does glass really do that?", same day).
- **No eyebrow label over a hero headline** (a small mono "Creator posts on X and LinkedIn" above the title was
  "remove these text", 8x POC brand hero, 2026-10-09). The headline opens the page on its own.
- **Hero titles stay clean and readable.** No object set inside a headline line (the orb in "Be the [orb]
  comment" was removed: "remove this"), and over a bright field the title gets a thin outline (2px text-stroke
  with `paint-order: stroke fill` plus a soft shadow). ("add borders to the hero titles so people can read it
  better", 8x Comment Desk, 2026-10-04)
- **Every word over a picture gets that border, without being asked.** Not only the hero title: any line set
  over a photo, a video or a bright field (the line under it, small labels, the logo strip) gets the dark outline
  (or a 1px ring of eight hard text-shadows) plus a wide soft halo, the line under it near full white, and a little
  extra dark behind the block. Judge it at the brightest moment of a reveal, while the veil is still fading in,
  not the settled state. The second time this was asked: "ensure u add borders to those text to make them properly
  readable" (the room under the 8x POC hero window, 2026-10-10).
  **But the border must not show as one.** On 8x LinkedIn the 1px ring of eight hard shadows was called out twice
  as an outline ("borders too agress again", the Team Desk sign-in over silk, 2026-10-12, after the same fix in the
  apps). Default to a soft halo only: dark words `0 2px 22px rgb(255 255 255 / 0.7)`, white words
  `0 1px 3px rgb(0 0 0 / 0.3), 0 2px 26px rgb(0 0 0 / 0.55)`; reach for a stroke only where a halo truly fails
  (white type on a very bright photo), and then thinner and fainter than you think.
- **A new page on an existing platform wears that platform's theme.** Its palette and theme switch, its typeface,
  its nav and footer, its hero language and glass; "fresh" means a fresh composition, never a new palette, serif or
  photography the rest of the product does not use. ("not in the color/theme of the rest of the platform at all.
  please try to match themes fonts etc", 8x Comment Desk, 2026-10-03)

- **A landing in a brand family moves like its siblings, or it reads as a slide show.** The 8x.business v6 landing matched its pinned hero (Orchid aura, CREATORS behind one person) but every section below was a statement, a paragraph and a static card grid: "it's all text jargon no proper animations and transitions like cool elements like the premium landing pages like the new 8x social or the life page it just looks like a boring slide show" (8x.business v6, 2026-10-31). The siblings are the bar: the 8x Social POC (https://8x-social-landing-page.vercel.app/) and the 8x.life v6 rebuild (https://8x-life-redesign.vercel.app, code on 8x-home `life-redesign-saved`). Their moves: a headline split by the person standing in it; a photo wall that assembles from one card into a crowd as you scroll; statements whose letters rise and scramble in; a pinned product scene that steps Brief → Creators → Review → Live as you scroll, the mock acting each step out; dot-field charts that draw; a split-flap "machine"; counters that roll into a giant figure; a dot world map that lights up; logo marquees. Before building any section of a sibling page, record the siblings (`scroll_frames.py`) and give every section one of their moves; reuse the sibling's own components where the code exists. A pinned hero is not a licence for static sections.

- **Depth and hover are part of the family look, not polish.** Right after the slide-show note came "look at all the 3d effect and the layers" and "and hover animations transitions" (8x.business v6, 2026-10-31). The 8x.life rebuild's moves, ported: every layer of a scene on its own depth answering the pointer (one listener writing --px/--py, CSS doing the motion); people as cut-outs a step nearer than their frame, head and shoulders standing above it, the print turning with the pointer; crowds and windows turning in space; floating cards at their own depths off a window's edges; pills with a light under the cursor, a magnet pull and a press ripple; cards lifting with a thin vertical-colour ring. Generate cut-outs on chroma green WITHOUT a scene as reference (Gemini copies the scene and ignores the green), ask for margin on every side, key offline, then zero the faint leftover alpha (alpha < 40) or a pale box shows round the person; rename the file after a re-key, next/image caches by URL.

- **A sibling's signature is not yours to repeat.** Having copied the 8x.life layered 3D prints onto the 8x.business landing on request, the next note was "i feel like the 3d layer effects are over used since we used it for social and life could u mahoraga and find other unique animations transsition and effects for the landing page that we could use?" (2026-10-31). A family shares tokens and type, not its showpiece moves: each product needs its own signature. Run a motion ten-reference page (recorded award and product sites, frames per site) and let them pick, rather than borrowing the sibling's trick. Also "very low quality" on a tile that opens at 2x: a scaled-up image must be served at the size it reaches (next/image `sizes` for its largest state).

- **Picked effects must become one story, not a collage.** After the Apple-style pass plus a second pick ("i like 7 as well") the verdict was "doesnt look like a cohesive immersive experience" (8x.business v6, 2026-10-31). Apple's page is cohesive because one object (the earbud) runs through every section in a new form and each scene hands off to the next on one ground. Do the same: pick the product's one object (here, one post), carry it from its first form to its last across scenes (silhouette, brief, creator, draft, live, copies in feeds, receipt), let the next scene open on the frame the last one closed on, keep one ground and one tile treatment, and cut any section that repeats a beat.

- **"Alive, like a movie" is scale, contrast and cuts, not footage.** After a cohesive Apple-style story the notes were "it looks like a slide show where social looks like more alive and like a movie", and, when generated footage went in, "no its not about gemini footage, just the wow factor is missing.. the dramtic ness" (8x.business v6, 2026-10-31). What the 8x Social page does that a polite page does not: type at the width of the screen (13 to 17vw), deep saturated grounds swinging to black and back like a film's cuts, one thing bursting into a crowd that fills the frame while the camera pulls back, a figure rolling up to the size of the screen, letters that scramble in. Cards on a pale canvas, however well animated, read as slides.

- **A headline number becomes a picture of what it counts.** Outreach's ray starburst behind the glue board's "22" was "too strong"; a quiet dot-and-ripple box was then "i dont like that whole box itself try somethign else, more visual" (2026-11-25). Show the thing itself instead: the 22 blockers as a map of real faces (stuck → fixer) joined by threads with a dot flowing along, the number small at the top of a plain card.
- **Display serifs are for words, not figures.** Italiana (the pinned reference's headline serif) on the big "22" and the stat counts drew "dont like the weird font for the number 22" (Hemanya's glue board, 2026-11-25). Keep a thin display serif to greetings and headings; set numbers in the UI sans, bold and tight, tabular.
- **An agentic dashboard is calm: one thing at a time.** Ten Dribbble "AI agent dashboard" picks (bento grids, ops rooms, approval consoles, KPI rows) drew "these seem overwheling" (Hemanya's glue board, 2026-11-25), and the board being redesigned was already "too much". For an agent's home, pull from calm sources (minimal AI assistant, agentic home screen, calm dashboard): one orb or one sentence, the few moves that matter, everything else a tap away.

- **No status pills.** A small rounded pill with a coloured dot and a letter-spaced mono label ("● STATUS · RECRUITING") laid over a hero photo drew "dont do these kinds of pills" (Cohescope redesign, 2026-12-04). The same goes for tag pills over cards and pill-shaped step bars: say a category in plain text (a mono line like "Note 01 · Wearables") and leave pill shapes to real buttons.

- **A framed shot is not a page in a frame.** LabX (a Dribbble hero drawn as one glass panel on a blurred blue photo) was built as glass panels floating on a fixed backdrop; first "make the main container a lil wider pls too much of background showing", then "remove the backdrop entirely i wnat it as one clean page" (Cohescope, 2026-12-04). Take a shot's panel, type, colour and objects, but build the site as one edge-to-edge page with sections split by hairlines; the presentation frame around a Dribbble shot is not part of the design.

- **A hero object stays big and bleeds, it is never boxed or shrunk.** On one continuous page the Cohescope hero watch first ended in a hard line at the hero's bottom ("smoother blend get the watch out properly since its one single page"); shrinking the cut-out to fit inside the hero drew "no keep the watch down and big, just let it bleed to next page" (2026-12-04). Keep the approved render with its natural depth-of-field blur (a sharp re-render cut out on grey read as fake: "the blur doesnt look natural like before"), keep it large and low, let it overflow the hero over the next section's top, and melt its edges with masks (a radial plus a top-and-bottom linear fade, intersected) so no edge of the image shows; clip the page only on x.

- **No numbered sections, and a faint wordmark is a solid tint.** Big thin "01 02 03 04" numerals over each section (copied from LabX's numbered row) "reads like a ppt"; drop them, footer link numbers too. A big faded logo drawn with a translucent stroke doubled up wherever the mark's own strokes cross (h stem into its arch, e crossbar into its bowl, p stem into its bowl): "fix these overlaps" (Cohescope, 2026-12-04). Give decorative marks a solid pale colour, never an alpha one.

## Copy and truth

- **Copy is direct and obvious, never a riddle.** Clever lines ("Be in the posts your buyers read", "Money moves only
  when the post does", "Your next launch deserves to be read") drew "make the copy not read like a riddle and make it
  seem direct and obvious and easily understandable everywhere, like look at naano.com" (8x POC, 2026-10-10). Read the
  references' copy in the pane first (naano.com, the client's own live sites), then write: the hero names what it is
  and the platforms ("Sponsor creator posts on X and LinkedIn."); the line under it lists what you do and get, in order
  (find, brief, approve, pay when live); section titles say what the section shows ("How it works", "How payment
  works", "Common questions", "Track every campaign in one place"); step titles are plain verbs ("Write your brief",
  "Choose your creators", "Approve every post", "Pay when it's live"); no metaphors, no wordplay, every fact the
  product's own.
- **Words that arrive with a transition come in while it is still moving**, not after it settles ("can the words
  appear a bit sooner"): the line written in the opening room fades in at about 60% of the opening.

- **Same copy, new look** for redesigns ("make sure that we convey the same copy but in this different
  visual/animation/transitional style yeah?", careNext). Shape it; do not rewrite it.
- **Nav bars are sleek.** A copy of the reference's full-width inset butter bar (64px, uppercase links, a black block
  button) drew "I don't like the nav bar it's not sleek" (Hemanya portfolio site, 2026-11-19). Default to a slim
  floating pill (48px, smoked glass of the page's dark tone, hairline border, light-weight links, one small accent
  pill button) that tucks away on scroll down and returns on scroll up, even when the pinned reference has a heavier bar.
- **A copied effect must still read on this page.** The reference's white "portfolio" over a mid-tone photo became
  white "hemanya" over a light grey studio and drew "not visible" (Hemanya portfolio site, 2026-11-22). Check contrast
  where the word actually sits; a big name on a light ground goes in dark ink behind the person (she overlaps the middle
  letters), and on a phone above her head so the whole word reads.
- **No fake window chrome on screenshots.** Red/yellow/green traffic-light dots and a fake browser bar over her work
  screenshots drew "i dont like thesse red yellow blue dots, can they just be however they are?" (Hemanya portfolio
  site, 2026-11-22). Show a site capture as it is: rounded corners, a soft shadow, a hairline ring, nothing else. This
  overrides "web products in a browser window" for portfolio work shots.
- **A real person's site uses their real photos, never generated likenesses.** Gemini portraits "made from her
  photos" for Hemanya's portfolio (a cover shot, a profile, colour-block portraits) drew "That is not how hemanya looks
  btw just use her actual picture" (Hemanya portfolio site, 2026-11-19), the second time after her about-me poster.
  Even when told "ai generate that pose", generation does not hold her face: cut her real photo out (rembg
  u2net_human_seg), crop it, upscale with Lanczos if small, and keep generation for objects and scenes without her.
- **A portfolio shows the work, not the person, and never pushes into a body.** Her photo in the hero, two features,
  a wall of portraits and a footer strip drew "Why do you have her pics everywhere", and a scroll-linked camera
  push-in (scale 1.22 from the bottom) on a back-turned pose drew "why does it feel like we are coming into her ass as
  we are scrolling down" (Hemanya portfolio site, 2026-11-19). Keep a person's photo to the hero and the about card
  (cropped to face and shoulders); every other picture is their work. A person in a hero stays still: move the type,
  the letters and the background around them, never zoom the figure.
- **No invented claims.** Samples are labeled and obey product facts.
- **Money flows in a mock are the client's real ones.** Payment methods, providers and their states come from the
  client's own app, never from what such products usually offer: a "Bank / PayPal / UPI" picker drew "we dont support
  all of these its just a seperate payout system" (8x POC, 2026-10-10). 8x pays creators to one payout route set up
  with its payments provider, money released to a wallet and withdrawn; read the app's payout screens first.
- **No promises about time.** "You're paid within seven days" drew "not a good promise to make" (8x POC, 2026-10-10),
  even where an old page of the client's said it. Say what happens and in what order (the fee is in escrow before you
  post and released once the post is live and verified), never how fast; "fast payouts" and "in minutes" are the
  same promise.
- **The client's live site is the source for their own facts.** When the user points at something of theirs ("those
  4 brands"), open their live site in the pane first and take it from there (8x.business's "Brands on 8x" strip),
  copying the real logo SVGs from the page; old repos and marketing branches lag or hold placeholders. ("chcek the live
  site itself 8x.business", 8x X + LinkedIn POC, 2026-10-09) When a name could be several companies ("Mate"), find
  the one the user named in their own messages or logs before taking its logo or facts: they meant mate-ai.chat, and
  an earlier demo had guessed usemate.ai.
- **Keep the original logo when asked** ("u can use the carenext og logo"), adapted in tone for the field.
- **A pitched redesign wears the client's own colors.** A pinned reference sets the layout, type and motion. Its
  palette does not carry over. careNext liked the VitAI build but asked for "their color scheme". So measure the
  client's palette (`capture_site.py` colors) at the start. Map it onto the reference's roles: their brand blue as a
  tint scale for the fields, their darkest navy as ink, their CTA color as the one action color. Their film posters and
  logo then sit in the world instead of clashing with it.
- **No em dashes in copy you write**; use a comma, a colon or a full stop. (8x.karma and 8x Meets enforce it with a
  test.) A client's verbatim copy keeps its own punctuation.
- **Sentence case** for labels, buttons and headings; no uppercase, letter-spaced labels in the 8x apps.

## Motion

- **Smooth, never blocking.** ("i cant even scroll to the next section form the hero section..") Compositor-only
  animation; no big blurs, no blended overlays, no width animations, no html smooth-scroll.
- **Really smooth transitions** ("make better transitions ... like really smooth transition"): a pinned hero receding
  under the next sheet, pages rising as a rounded sheet, films opening from their place to full screen.
- **Films open to full screen and play; nothing pins** ("have a section to make it go to full screen and play if
  needed no need to pin it tho!").
- **Sliders keep moving while visible** ("hero section not moving to the next product when in focus"): no
  hover/focus pause on a full-screen hero; a pause button instead.
- **Nothing cut off at the end** ("feels cut off", the footer wordmark): scroll-linked ranges must be reachable.
- **Copy a reference's motion frame by frame, not from a few stills.** When a pinned reference is a video, seek it at
  10fps (`scripts/seek_frames.py`), lay out 3-second strips, and write the motion down before building: how text
  enters (PvX: each word fades dim grey to full colour with a light blur, left to right, ~100ms apart, not a
  slide-up), how cards enter (blur to sharp, staggered), what animates after landing (counters, bars, a dot on rings),
  what drifts forever (glow, lines, logos). ("ur not getting the frame by frame transitions and animations", 8x POC on
  PvX, 2026-10-09)
- **Motion follows the reference's temperament.** A calm, precise reference gets small quick motion (14px lifts that
  finish early, photos settling from 1.04, corner ticks drawing in), never big floaty reveals or a receding hero.
  ("the animations transitions all suck", 8x.careers + Playmakers, 2026-10-04)
- **Textures can answer the pointer.** Halftone dots read as metal: they light up around the cursor with a sheen,
  through one throttled listener and a CSS mask on the same dot grid, off for touch and reduced motion. ("the
  background reacts to the hover since its like metalic dots", Stackly language, 2026-10-04)
- **Exits are animations too.** Whatever comes out of something goes back into it on screen, timed to the scene (the
  objects shrink back into the orb as it starts to wobble), never a cut to nothing. When a CSS cycle follows a video,
  drive it with a clock that only moves forward: wrapping it to zero at the video's loop made the later set vanish.
  ("i dont like how at the end of it the out side graphics just disappear instead of their animation of going inside
  when the bubble rotates again for the next cycle", Mattered hero, 8x.careers + Playmakers, 2026-10-04)
- **Only a marquee auto-advances** (8x.tweets), plus a hero slider that has a visible pause button (careNext).
- **No CSS filters on playing video.** Bake tints and grades into the file; a filter over a playing video let dark
  pixels escape the stage's rounded corners.
- **A hero video is sharp and plays at once.** Generate it at 4K, slow it only by a whole factor at the source's own
  24fps so every other frame is a real one, and encode per screen: AV1 10-bit at 2560 wide with an H.264 fallback,
  a portrait cut of the centre for phones, `+faststart`, the poster the exact first frame (`scripts/hero_loop.py`).
  The `<video>` is in the server HTML from the start, never mounted after load or idle, and its files are cached.
  A 1600px VP9 at 0.4 Mb/s, resampled to 30fps and mounted after load, was "so low quality and doesnt even load
  properly.. v unoptimized" (8x Comment Desk, 2026-10-04).
- **A heading is never blurred where it is read.** Word-by-word reveals (dim and blurred to sharp) start as the
  heading enters the bottom of the screen and finish within about a second, so it is sharp by the time it reaches
  the reading line. A reveal that waited for the block to be 18% inside the screen, then took 1.6s, was caught
  mid-way: "blured" (8x X + LinkedIn POC, 2026-10-09).
- **Reduced motion shows the finished state**, never a blank or half-revealed section (huly's answered state), and
  live motion pauses when it is off screen.

## App UI

- **A port of an approved mock is the mock, screen for screen.** When a proof of concept the user approved becomes the
  real app, rebuild each page from the mock's own markup (its sections in its order, its cards, type, spacing and
  copy) and swap only the data and the actions for the real ones. A restyle of the old page in the new colours drew
  "the poc dashboards are wayy better.. u didnt even keep any faitful for the poc" (8x brand app port, 2026-10-11).
  Put every screenshot beside the mock's before calling a page done. Where the real product has a part the mock lacks
  (a fee disclosure, team scopes, show-once keys), draw it in the mock's own visual language, never as the old widget.
- **Real data is longer than mock data: give every card one short line.** A mock's "Founder, devtools" becomes four
  lines of LinkedIn headline and a name with its certificates. A person card prints one line of name (ellipsis) and one
  short line under it, what they do and where ("influencer marketing · India"), the same rule on every page. "too much
  from the head line and big names", then, pointing at the creators tab: "i like how this is instead of the dashboard"
  (8x brand app, 2026-10-11). Test cards with the longest real names and headlines, not the mock's. The figures match
  too: an estimate the creators tab shows ("~$135, est. per post") shows on the dashboard and the campaign page as well
  ("estimated price? why not showing in the dashboard..").
- **Text on an accent takes that accent's ink, in every theme.** A pill or button filled with the primary uses the
  token made to sit on it (--on-pri), never a hard-coded white: the dark theme's primary is yellow, and white on it
  "cant read here" (the working-as pill, 2026-10-11). Check every filled control in both themes.
- **No outline on text over silk or photos.** Legibility comes from a scrim or a soft wide halo, never from 1px
  text-shadow offsets round each glyph: those read as a border on the letters. "the border on text is too visible"
  (8x brand app, 2026-10-11).
- **Chat runs edge to edge, in a fixed frame.** Messages fill the width beside the rail and the full height at any
  window size, never a centred max-width page with empty bands either side, and only the list and the conversation
  scroll: the page under them never does. "for messaging use edge to edge properly", "why can i scroll on the
  outside container?" (2026-10-11).
- **A dot means one thing: something for you to answer.** An unread dot on a conversation is for a message the other
  side wrote that you have not read; your own messages, system notes and pending decisions never light it (the line
  under the name already states a decision). "why is there a dot when there is nothing to reply to?" (2026-10-11).
- **A sheet's close lives in its corner.** Never at the end of the actions row, where it reads as an action and pushes
  the actions around ("the close icon is at the wrong place"). A profile sheet shows the person, their numbers and
  their work, not their bio ("no need the profile bio", 2026-10-11).
- **Long text takes the whole width.** A headline or description gets its own row across the full column, never a
  narrow column beside buttons with empty space next to it. Measure the line count with the longest real text before
  shipping: "why are u not using proper width for the headline are u dumb" (2026-10-11).
- **Filters sit in one neat row at the top.** Search beside the title; then one row of segments and dropdown pills
  (who, network, place, size, topic), each pill tinted while it narrows the list, with the order and its direction at
  the row's far end. Never a sprawl of raw tags as pills: noisy data (a creator's LinkedIn skills) goes in one "Any
  topic" dropdown of the most common values, cased properly ("AI", "SaaS"). "proper filters like the legacy
  8x.business that was much neater at the top", "the current page also has random topics all over the place" (8x
  brand Creators page, 2026-10-11). When a rebuild drops filters the old page had, bring them back in the new kit.
- **A person's work sits on the person's row, and quoted text is a preview.** Two tabs that list the same people
  (a campaign's Creators and its Results) are one tab: each creator's row carries every post with its figures, and the
  totals head the tab. A post quoted inside the app shows its first three lines with a way to open the original, never
  the whole wall of text: "merge creators and results tab in the campaign workspace and do not expand the post fully"
  (8x brand app, 2026-10-11). Drafts awaiting approval are the exception: they are read in full to be approved.
- **A list of thousands is pages, and the market is browsable.** A long roster or an index splits into numbered pages
  (24, six rows of four) with "1–24 of N" and Previous / pages / Next, and a page turn lands back on the filters and
  the first new row. When a rebuild drops the old product's reach (the 250k creator index), bring it back: "u are not
  tapping into the 250k creator index, and could u split by page in the creator discovery like the legacy one"
  (2026-10-11).
- **Faces of people are stored, not hotlinked.** Any list of people (commenters, reactors, applicants) shows their
  photo, copied once into our own bucket and drawn from there, with initials only when there is none; CDN addresses
  like LinkedIn's expire in weeks. "render pfps for these as well and store them properly instead of refetching"
  (2026-10-11).
- **Fill a product's gaps without its sprawl, and keep its parts.** When a rebuild takes over a product, carry what a
  customer needs (team, sign out, notifications, receipts, ending or rerunning a campaign) and leave only the sprawl
  behind: per-campaign settings rails, workspaces, roles. "Keep it simple" cuts settings and steps, never the
  product's parts: a campaign keeps its tabs (shortlist, applications, creators, drafts, results, share, brief), an
  agency keeps its clients and the review link it hands them, the builder keeps invite only and drafts read first.
  Make each part simpler instead of removing it. Actions sit in an object's head (a More menu for the rare ones),
  settings are one tabbed page, and flows go straight to the thing (invite from the campaign opens Creators aimed at
  it; edit opens the same builder, saved in place). ("drop unecessary things and overly complicated stuff like
  campaign workspace settings etc etc ykwim? keep it simple keep it modern rework the flows to be more direct and
  straight forward", then, after the tabs, the agency view, review sharing and the builder's switches had gone with the
  sprawl: "what happen to different tabs on the campaign workspace ... and for agency view, clients and company and the
  campaign review sharing thing, and during campaign creation draft review? invite only options are missing", 8x brand
  app, 2026-10-10)
- **Words over silk or a photo get a border, everywhere.** ("add borders to text everwhere", the dashboard banner,
  8x POC, 2026-10-10) One shared text border (`--edge` in globals.css, which follows the theme; `--edge-photo` for
  white words on photographs) goes under every word sitting on the silk or a picture: banners, glass tiles on silk,
  empty-page rooms, creator cards, captions, cover chips, and the sign-in room. SVG marks get the matching
  `--edge-mark` drop shadow.
- **An empty page is a room, not a text box.** A lone line and a button on a blank page drew "use the space here for
  something cool.. instead of this lame shit" (8x POC Campaigns and Messages, 2026-10-10). Fill the page with the
  product's ground (the silk room). Put the way in on glass with its real actions (the two ways to start, opening the
  next screen at that step). Beside it, put a picture of what will fill the page: the creators who match, or a sample
  thread arriving line by line, labelled as a sample.
- **No verification boxes after onboarding.** The "Checked against <site>" card on the Company page drew "here not even
  needed this box". The checks belong to the moment of the scan. Afterwards that space shows something the user acts
  on: the live card creators see, and who the topics match as they are edited.
- **A step fills the screen, with something worth the space.** ("empty space at the bottom", the brief builder, 8x
  POC, 2026-10-10) The panel runs to the foot of the window. The last block takes the room left, and it must be useful
  there: a box to drop the brief's images into on page one, and the creators who ask within the typed price on page
  two. Padding out a gap does not count.
- **Edit a thing where it is.** The banner gets its own "Edit banner" button on the banner in the preview (presets, an
  upload, a dropped picture), never a picker on the form beside it. ("have edit button on the banner itself instead of
  on the left pannel", same day)
- **A preview's facts are labelled.** A bare value over a small word ("– a post") was read as a missing post count
  ("the post number doesnt reflect on the side preview"). Each fact gets a label above its value: Posts, Price,
  Out by, Creators.
- **Don't say what the product does anyway.** "Every post opens with #ad, and you approve every draft first" drew "no
  need to mention this"; the explaining line under Go live went with it. A footer holds buttons, plus a warning only
  when something is missing.
- **No sidebar toggle.** The rail sits tucked to its icons and opens in place on hover with 8x.tweets' motion (only
  its width animates, the words fade, the page glides on the compositor). ("on the side bar no need the collapse
  button and get the sidebar animation and smoothness from twitter"). No group labels in it either ("i dont want your
  company label at all"). It must feel smooth, not fast. "opens slowly but collapses too fast" came first. A sharp
  220ms ease-out then drew "opens too fast as well seems jumpy instead of smooth". The jump was the page re-laying out
  as its column narrowed. Sliding the page whole then cut it off ("cut off on the right side when sidebar is open
  instead of resizing"). The answer is to animate the grid column itself, so the page resizes as the rail opens, on one
  soft curve (see app-ui.md, Rails).
  Leaving the window past its edge must not close it ("if i move the mouse of the left most edge, the side bar is
  closing").
- **Logos are sharp.** A site's PNG icon shrunk into a rounded tile reads "low quality and less sharp". Draw known
  brands' marks in code (vector), and fall back to the site's largest icon only for unknown companies.
- **Side-by-side columns end together** ("height match"). The flexible block (a grid of tiles) takes the height the
  other column sets.
- **A step in a flow fits one screen.** ("make it fit prefer no scrolling", on the onboarding "Looks right?" step,
  8x POC, 2026-10-10) Onboarding and builder steps are measured at 1280x800, 1440x900 and the user's own window, and
  fixed until nothing scrolls: fields share rows in two columns, text boxes grow with their text instead of scrolling
  inside, a note that repeats the step pill goes, and short windows tighten type and spacing. Long pages (dashboards,
  lists) may scroll; a step should not.
- **Custom scrollbars everywhere.** ("have custom scroll bars everywhere", same day) Thin, rounded, in the theme's
  own ink, no arrows, on every scroller: the page, panels, lists, text boxes. Never the grey system bar.
- **Every flow is obvious, and nothing complex stays.** ("make sure all the flows are obvious and make sense do not
  keep anything complex in the rework okay?", 8x POC brand app, 2026-10-10) What that cut:
  - one money step: approving a creator holds their fee in escrow there and then (adding money first if the wallet is
    short), not "Approve" on one tab and "Fund escrow" on another;
  - one page per thing with the next step inline where the item is: a campaign is its applications, then every creator
    as a row carrying the one button that moves them on (approve the post, pay them), then the brief; no tabs to hop;
  - no dead or half options: a "Talk to us" that can't book, a "Save draft" that can't be reopened, "Invite" on someone
    already on the campaign, a draft-review switch, post types, segments and a cover picker all went;
  - only questions whose answers change something: the onboarding questions nothing used were cut, leaving website,
    "Looks right?", welcome;
  - every action shows its result where you are (a toast when the item leaves view), and a badge sits on the place you
    act, not on a page that only shows.
- **A link people are sent reads in full.** No sign-in gate or blurred "sign in to read the rest" over a brief or other page
  shared for outreach: signing up is the call to action, never the price of reading. ("looks ugly fix it, they can read it
  freely", 8x.tweets Kylon brief, 2026-10-07)
- **A long ask is a list, not display type.** One lead line at the large size, then numbered cards with a bold title each,
  the way "What you'll make" reads. A paragraph of six angles in 28px type was the "ugly" (same brief).
- **Brands wear their real logo, in mockups too.** An initial in a tile is a fallback, not a design. When asked, take the logo from the
  brand's own LinkedIn company page (the `company-logo_200_200` image), keep our own copy, and show it on the page and its
  share image. ("put their actual logo get the link from linkedin") The same holds for the product mockups on a
  landing: invented sample brands in letter tiles ("Lumen", "Fieldnote") drew "proper logos, and can brands on 8x shown
  in this section directly" (8x POC, 2026-10-10). Use the client's real customers (8x's "Brands on 8x"), each as the
  app icon its own site serves (read the favicon SVG and the touch icon's pixel colours in the pane, then draw it in
  code so it stays sharp), and put the customer logos right under the hero's first line, not only in a row far down.
- **A page says each fact once.** Hero chips, fact tiles and a sidebar that repeat budget, deliverables and dates, plus a
  second timeline, read as "too much text". The hero says only the state, the tiles hold the facts, the side card is the
  way in. Each angle is a title plus one line (the hook), not its step-by-step. (same brief, 2026-10-07)

- **A Dribbble shot's scale is an artboard, not a screen.** Matching the pinned bento's proportions at 1600px made
  the gauge panel alone fill a 1913x1003 window: "too big" (8x priorities dashboard, 2026-10-29). Copy a shot's
  composition and ratios, then size the app so the whole summary (both bento rows) plus the start of the list fits
  one laptop screen: 15–17px card titles, 13–14px body, ~52px rings, ~24px panel padding. Screenshot at the user's
  real window size before showing.
- **An app is pages, not one long scroll.** A dashboard that stacked the summary bento over every list drew "please
  dont have so much scrolling split them into different pages" (8x priorities dashboard, 2026-10-29). Give the
  summary its own page that fills the window, put each list (per priority, per project, overdue) behind a tab with
  its count, and split long lists into numbered pages sized to fit the window (measure rows, shrink the page size
  until nothing scrolls). Summary cards link to their page rather than scrolling down to a list.
- **A rail widens in place** and pushes the page; never an overlay sheet. Opening and closing feel equally smooth
  (close was "instant", open "slow"); animate the rail's width and translate the page on the compositor.
- **Fast feel**: skeletons on click, instant press feedback (global `:active` scale .975), spinners on submit.
- **Lock heights** of paired cards so a grid row does not jump ("lock the height of the card and the quick action
  div"), and keep boxes symmetric.
- **Full-screen messaging** like LinkedIn's, bubbles reaching the edges, no wasted bottom space.
- **Agent and chat views sit on a quiet ground.** No photograph or busy picture behind a working conversation: a
  plain warm field with the baked grain, and the glass reads by its edges. Photographs belong to the landing.
  ("the background in the agent view is distracting keep it simple there", 8x Comment Desk, 2026-10-03)
- **App screens carry almost no copy.** No explainer paragraphs, kickers, sentences under starter cards, rail intros
  or footnotes: an empty app screen is one line, the action itself front and centre (the composer, as on the
  landing) and a few one- or two-word chips; a press that sends a long instruction shows only its short label in
  the bubble. ("why internal platform so text heavy? what is worng with you", 8x Comment Desk, 2026-10-04)
- **One product, one world.** A product's own app screens match its landing: its quiet ground and white glass, its
  pills, icons and type carry over, light only if the landing is. ("make the desk match the landing too", 8x
  Comment Desk, 2026-10-04) The landing's picture of the app is drawn with the app's own classes under one shared
  palette class, so it changes when the app does; a mock left in the old dark desk drew "change this mockup".
- **App rails are clean.** No picture, render or graphic in a rail, even the landing's own hero field: plain white
  glass with the actions on it. ("dont like the graphic on the side bar, would prefer it clean", 8x Comment Desk,
  2026-10-04)
- **Agentic first means a real agent, not a command bar.** An agent bar is a tool-using model with complete context
  on the user (calendar, people, history, where they are in the app), many tools (reuse the product's MCP tools),
  the power to drive the app (navigate, open sheets, highlight) and rich cards in the thread that act in place (a
  recording card that plays right there, Join on a meeting card, confirm before anything that emails or changes
  data). A keyword router with canned replies was the first pass and got "the agent should have many tools +
  complete context on the user + browser navigation + rendering archive meeting preview cards so u can directly
  playfrom there and so much more" (8x Meets office, 2026-10-07).
- **A card is the answer; the text doesn't repeat it.** When the agent shows a day, recording, meeting or list
  card, its text is one short line ("Here's your day.") or only what the card can't show. Tell the model next
  to the tool result, not just in the system prompt: the system rule alone still echoed. ("duplicate
  information", 8x Meets office, 2026-10-07)
- **No "You" badge on your own tile**; its tint marks it. ("remove the you text", 8x Meets office, 2026-10-07)
- **Name things by what the user sees.** The guard on an uninvited room is "Ask to join" everywhere, never
  "knock", in copy and in code names. ("dont call it knock..", 8x Meets office, 2026-10-07)
- **No landing page unless asked.** An interface ask ("change the interface", "show me a poc") is the app screen
  itself; skip the ten-reference landing flow. ("we do not need any landing page", 8x Meets office, 2026-10-07)
- **Merge what belongs together** (profile + account, earnings + payouts) and remove grouping that adds nothing.
- **A light-only product is checked under the dark theme too.** Global classes that switch with the platform theme
  (the silver `sheen` text) turn white in dark and vanish on the product's white cards; inside a scoped light world,
  figures are plain ink. ("not readable", 8x Comment Desk stats, 2026-10-04)
- **Two themes are equals** (8x Meets): every color declared in both, every text pair at 4.5:1 in both, background
  video graded per theme, every surface captured in both.
- **Color means something**: one action color; red and amber only for state; identity colors never red, amber or
  green.

## Learned on the 8x ecosystem site (2026-10-10)

- **No custom cursor dots.** A follower dot drawn on top of the page read as a stray black dot on the buttons:
  "remove this". Keep the native cursor; put the hover delight into the element itself.
- **A ribbon wraps around a person, it does not sit behind them.** Draw it twice: the loop behind the cut-out and
  only the crossover stroke in front ("the infinity loops around him not behind him").
- **Colour on hover is a layered pair, painted like liquid.** Generate the portrait in full colour, derive the B&W
  layer from that same file (so they line up pixel for pixel), and let an ink-particle mask with a goo threshold paint
  the colour in under the cursor, with a slow ghost trail when idle ("layered assets one with color and one without
  color ... fluid color when hovering", after the Ferrari site). Never put a CSS mask-image on an element whose canvas
  redraws every frame: it repaints the whole layer each frame and cost 15fps.
- **Brand graphics touching a person are rendered assets, not code strokes.** An SVG loop (even split front/back) read as "some drawings": render the ribbon wrapping the person in one Gemini image (cut-out + the board's loop slide as refs, chroma key opposite to the ribbon colour), and re-roll any take that loses the shape (a clean ∞, not orbit rings).
- **Team touchpoint mocks are inspiration, not layouts** ("do not straight up copy these but u can do something with
  them"): take their rules ("a dot is a person", halftone with one colour object) and build new pieces from them.
- **Backgrounds bleed to the body's edges; content fills the page** ("use proper width on the team desk", 8x Team
  Desk, 2026-10-13): a silk backdrop clipped to a 1400px content box showed hard vertical edges on a 1914px screen,
  and a 920px chat column left half the screen empty. Anchor the backdrop to the full body beside the rail, run the
  page at 1600px, and spend the width on a second column (the draft beside its image) instead of long prose lines.

## Learned on the 8x dots site (2026-10-13)

- **Dot people are real people: in colour, detailed, faces finest.** Grey bead figures were asked to carry colour "like their clothes and all", and to be "more detailed". The fix: sample full-colour studio photos per bead, weight density to edges and features, and calm the breathing motion on people (it smeared them). Then "more detailed face models pelase? smaller dots? for the faces?": faces need 2–3x smaller, denser dots than clothes, so eyes, mouth and hairline read.
- **A crowd has no duplicates and nothing cut off.** A close built from the same five people repeated, and clipped by the footer and its wordmark, drew "duplicate and cutting off". Generate a crowd of distinct people. Give the crowd, the copy and the footer each their own room.
- **First paint never stalls.** Sampling every formation on the main thread at load made the hero "lag for 1 or 2 seconds". Precompute formations offline into compact binaries, load the hero's first, stream the rest after first paint, and measure long tasks before and after.
- **Dotted outline type is crisp.** Dashes drawn as little scatters of dots made the round letters look hairy ("the "e" can be better"). Put dots exactly on the stroke centreline, evenly spaced, one size, with no jitter or breathing on type.
- **Solid colour fields per product are a keeper.** The user picked direction B but asked for C's full-bleed product-colour grounds ("i like the solid background colors u used on c during products part"), and the dotted outline word along the bottom. Crossfade the fields in OKLab so no handover goes grey.
- **Icons and infographics are welcome in a dot world.** Replacing product icons with people was waved off ("i dont mind the icons and infographcics and all btw its cool"). Don't assume every formation must be a figure.
- **Text never wraps early when there is room** ("for the text use the full width do not wrap it unecessarily if u
  have the space for it, make it a standard", 8x brief page, 2026-10-13): a 658px prose cap left a brief at half its
  panel on a wide screen. Body text gets no ch/em/px measure; the container sets the width. Caps stay only on
  containers (dialogs, forms, bubbles), balanced display headings and truncated cells.
- **Morphs are organic, never a wipe.** A straight left-to-right sweep left a hard vertical line through the crowd and a crisp rectangular hole at the front ("too sharp in most transitions looks like boxes rather natuural"). Drive each dot's start time from a smooth noise field plus jitter, so the front is a soft wandering edge many dots wide. Overlap leaving and arriving dots so density never drops to zero in a region. Check frames at 20–80% of every handover for any straight edge or box.
- **Chat screens follow Stellar, on one scrolling page** ("bad ui look at https://github.com/N1kky-wed/Stellar for good
  chat interface design", "there are scroll bars inside scroll bars etc make it one clean clear ui seemless page",
  8x Team Desk, 2026-10-14): replies sit on the ground with no box (a box per answer plus a box per card read "all
  over the place"); your own message is a quiet glass bubble, not a loud fill; the chat list is small cards under a
  heading, an outline New chat and search; the composer floats as a glass pill pinned to the foot. The page is the
  only scroller: never a scrolling thread inside a scrolling page. Generated media for an item starts by itself.
- **Things enter from somewhere, never pop in.** Composited coins that appeared whole at a shop's arch drew "coins coming out of no where". Anything that leaves an object (coins from a door, cards from a slot) is revealed by the object's own geometry: mask it with the door's wall so the leading edge shows first, with interior shade at the mouth.
- **The 4K rule applies to every hero film, generated plates included.** A 1080p Veo plate upscaled to the hero drew "low res video" (8x Referral, 2026-10-16). Ask Veo for 4k, composite at full size, and compare a 100% crop against the still before shipping.
- **One scene, one video: reach for Gemini Omni before compositing.** A Veo people-only plate with code-drawn coins on top drew "are coins and the hero section not the same video? u are under utilizing gemini omni" (8x Referral, 2026-10-16). Generate the whole scene in one Omni take: same still as first and last frame for the loop, 4k, and the reference's own motion as a 3s `<VIDEO_REF>`. Fix flaws with short conversational edits ("... Keep everything else the same."). Composite only if Omni truly can't hold the motion.
- **A rolling object stays in the film, and it must truly roll.** Thirteen Veo and Omni takes either slid the 8x coins, flipped them or made them hop frame to frame ("the coins are not rolling and some frames are skipping randomly not smooth loop", 8x Referral, 2026-10-16). Moving the coins into a three.js layer was waved off ("no i think u can make it roll properly actually").
  - First make the motion physically right in a composite (rotation = distance / radius, emerging behind the scene's own wall).
  - Then hand that clip to Gemini Omni as a video edit, or as a `<VIDEO_REF>`, so one model renders the whole scene with the correct roll.
  - Before shipping any film, run a per-tile frame-diff check over the whole loop, seam included. Even timestamps can hide content that jumps.
- **A hero built around one novelty object is a gimmick, however well it moves.** The 8x Referral clay storefront with people walking in and coins rolling out took four rounds of polish (sharpness, coins emerging, true rolling, no skipping) and was then dropped whole: "not happy with the gimic overall, lets try something else" (2026-10-17). When a direction's whole point is a trick object, show the ten-reference page again before polishing it further; polish cannot save a premise the user has gone cold on.
- **A word-behind-the-picture hero needs the picture shot for it.** The Yates cut-through (giant word, subject layered in front of its lower half) only works when the still has empty field above the subject: a sky band, the subject's top edge below the word's cap. Full-frame subjects hide the word entirely, and a word behind a centred subject shows as a fragment either way. Brief the stills with the framing numbers (horizon at ~0.36, subject top at ~0.55), make alpha cut-outs offline by keying the field (not luminance: pale sky is as bright as paper), and give inner pages the photo without a word. (8x Referral paper direction, 2026-10-17)
- **Two whole directions bounced on one site: a pick is a layout, not a mandate for the representation.** 8x Referral went clay-storefront-and-coins (dropped: "not happy with the gimic") and then Yates-style giant word behind luxury stationery (dropped: "not a fan start from scratch", 2026-10-17). Both were faithful to their reference and polished; neither landed. Before a third build on the same site, ask one question about what they want the page to FEEL like, and put the representation on the ten-reference page as a choice (several subjects per layout), not just the layout.
- **Category searches on Dribbble return template-grade work; after one bounced round, change the source.** Three ten-reference rounds for 8x Referral came from Dribbble searches ("referral program", "private bank", "wealth", "poster"); the third drew "simple and lame and cringe these aree" (2026-10-18). For the next round, pull from award galleries of shipped sites (Awwwards Sites of the Day and of the Month, Godly) and screenshot the live sites at 1440, so every pick is real, finished work with motion behind it, not a Dribbble mock.
  **Change the one thing they pushed back on, never swing to the polar opposite.** Reading "they dont fit the product" as "Dribbble is bad, go to shipped award sites" drew "stop always asuming the complete polar oposite" (Pipo landing, 2026-11-27). Keep everything they did not reject (source, format, page) and move only what they named.
  But Dribbble itself is fine: when I said a new round would use "real shipped sites, not Dribbble templates", the reply was "there is nothign wrong with dribble templates.." (Pipo landing, 2026-11-27). A bounce is about fit, not source. Pipo's first ten were bounced as "they dont fit the product we are trying to go for": the fix was the product's own concept (a messenger-bird agent), not a different gallery.
- **Match the ambition to the page's job.** For the 8x Referral page, Dribbble category picks were "simple and lame and cringe", and Awwwards showpieces (Zentry, Lusion, Igloo, Lando Norris) were "too much for a referal page" (2026-10-18). A utility page for partners sits between the two: crafted and specific, not a portfolio stunt. After two bounces in opposite directions, stop showing reference pages and pin the weight with one concrete question anchored to sites the user knows.
- **A faithful layout is not a finished page: match the reference's density, then add the pictures it would have.** The Rogo rebuild of 8x Referral copied Rogo's split sections with small grey UI cards and text rows, and set three lines of 140px headline plus a three-line paragraph in the hero: "the other sections and simple and plain, and also too much text in the hero section" (2026-10-18). Rogo's hero is one line and two short lines under it; keep a hero to that, shaping the client's copy to a fragment rather than setting the whole paragraph. Every section below needs a picture that fills its frame: real faces, photography or film of people at work, UI that fills its panel, never a small card on an empty grey field or a list of text rows.
- **A hero line says what the thing is, in plain words, with no numbers.** "Earn 2% when they sign." read as "still too much random text in the hero title instead of being clear", and asked to choose a line the user said "no numbers theres" (8x Referral, 2026-10-18). Name the thing and the action ("Introduce brands to 8x."), keep figures for the sections below.
- **A pinned reference's typeface is part of the pin.** Swapping Rogo's Arizona Mix for a loosely similar serif drew "i want the font to be same". When the face is commercial, say so, offer the licence, and otherwise test every free candidate against a crop of the reference headline with an overlay and a score; never pick by eye from a shortlist of three.
- **Pointer effects are small and physical, never a glow.** A 400px lit patch following the cursor over Rogo-style scales drew "this glow is too agressive i need something more subtle and better animation like scales flipping to a different color when i hover? ... keep the effect radius small" (8x Referral, 2026-10-18). Make the texture's own pieces move (scales flip to a back colour, about 2–3 pieces across, then flip back after a beat; 3–5 across was still "reduce the radius even more"); no light patch, no field-wide lean.
- **Never show a page whose centrepiece is still a stand-in.** The Lanes landing went out for review with a placeholder SVG sphere where the real WebGL night globe would go, and drew "there is no real globe.. looks trash and fake" (2026-10-18). When the hero object is being built in parallel, wait for it (or show only the sections that are real) before sending tours; the hero is what gets judged first.
- **No coloured glow washes.** Soft violet radial glows behind sections on the Lanes landing drew "i dont like the weird purple glow on the rest of the landing page" (2026-10-18). Light comes from the page's real object (the globe, a film, a photo) or from grain and edges, never from big blurred colour blobs behind sections.
- **When the hero is a 3D object, it carries the whole page.** "utlize the 3d globe more throughout the landing page" (Lanes, 2026-10-18): one persistent object that the scroll moves, zooms and re-stages per section (a call zoomed in, the boundary around your server, everyone at the close), not a hero ornament followed by flat sections.
- **Section motion has to be studied and choreographed, not default fades.** "the rest of the landing page animations and transitions and v simple and lame not godly at all.." (Lanes, 2026-10-18). Record award sites scrolling (`scripts/scroll_frames.py`), write the move each section borrows, and make sections pin, scrub and hand over to each other.
- **Position the product by what it means to the buyer, not by the mechanism.** A self-hosted meeting platform pitched as "Video meetings that run on your own server" drew "the moto is connecting remote companies together not some ooo video calls bull shit" (Parley, 2026-10-18). Lead with the outcome the company buys (a team across countries working as one), and keep the mechanism for the sections below.

- **Natural colour on real-world things.** "in the light mode the water is too vibrant" (Parley, 2026-10-18). Saturated brand blue painted onto the day globe's sea read as a toy. Real things (oceans, land, skin, sky) take their natural, muted tones, here a deep steel blue (#21426e) and not the action blue. Save the saturated brand colour for the lines and marks laid on top, so they read first.

- **Liking one element of a site is not a pin for the whole page.** The user praised edolus.com's Earth ("so smooth, and good looking than the actual earth model") and its cloud-dive transition; a full rebuild of Parley in Edolus's world (orbit film, scroll-scrubbed dive onto a city, HUD frames, mono callouts, glass cards, a server hall) was "dont like it scrap this idea" (2026-10-27). Treat a liked element as an ingredient on the ten-reference page, and confirm the whole-page direction before building a site around one reference's spectacle.
- **"Look at X" means take its look, not its story.** Told "look at social landing page its background", I rebuilt 8x.business section for section as 8x Social's page (its statements, wall, machine, three ways, map); the user: "why did u copy it exactly.. no structure no nothing.." (2026-11-08). A sibling site lends its world (grounds, imagery density, type scale, motion), while the project keeps its own section structure and content. Say the mapping (their look, our sections) and get a yes before a whole-page rebuild.
- **Floating elements carry real content and tell the page's story; never empty decorative panels.** Generated glass panels revolving around a creator's head (skylines, blank charts, empty tiles) drew "can the floating elements make sense? they seem a bit random now.. some of them are even empty.." (8x purple hero, 2026-11-08). The fix the user proposed: "make a layered image separate to the background and code the 3d floating tiles revolving urself". Cut the subject out (generate on a chroma screen, `gemini_image.py --key blue`), lay coded tiles on a tilted ring that pass behind and in front of them (z switches at the ring's sides), and give each tile one step of the product's story with real-looking sample content.
- **"Brand identity theme" means the brand kit is the spec.** For any 8x page, open the 8x brand kit (`Downloads\8x-brand-kit.zip`, skill `0 Start here/8x-brand/SKILL.md`) and take its fonts (Archivo 900 width 62 capitals, Hanken Grotesk, Geist Mono for values), the vertical's aura and palette, the drawn logo (never typed "8x") and its photo looks. Paper grain like 8x.social: a baked tile at 128px over the whole hero.
- **A pinned reference's composition is part of the pin.** Given the Dezmo hero (a face dead centre with glass panels wrapping the head), I set the creator to one side with flat tiles drifting round her; the user: "no i want it as the center piece as shown in the referces" (2026-11-08). Centre the subject as the reference does and build the orbit as a real 3D carousel (CSS preserve-3d with the cut-out as a plane at z 0, so the browser occludes far panels), with content on both faces of every panel, since a blank back reads as an empty panel.
- **When the reference's magic is photographic glass, render it in the picture, not in code.** Coded CSS glass panels on a 3D ring around a cut-out drew "not getting the seemless futuristic glass feeling like this, uses the same setup same image everything same.. stop using images from brand identity" (8x purple hero, 2026-11-08). The Dezmo-style hero is one image where person, glass, refraction and light arcs are rendered together; generate it that way (Gemini 3 Pro with the reference plus the subject as refs), let Gemini set the short panel labels (check spelling, edit single panels with the image itself as ref), and let the page add only the type. "The exact same image" still never means lifting the reference's own artwork; match its framing, light and glass one to one with our subject and content.
- **"Code the rotating parts" means real 3D, not a film and not flat CSS.** After a Gemini Omni loop of the glass ring: "not video i wanted u to code those rotating parts with the same 3d thickness and depth and precision" (8x purple hero, 2026-11-08). Build it in Three.js: the subject as a cut-out plane inside the scene (an alphaTest copy for depth and transmission, a soft copy for hair), panels as extruded rounded rectangles with a bevel, tessellated and bent onto the ring, MeshPhysicalMaterial with transmission and roughness so they frost and refract what is behind, an environment map for the edge highlights, labels painted on canvas in the brand font on both faces, and size each label panel to its measured text.
- **Never key a hero subject off a green screen; cut it from its own background.** A Gemini green-screen cut-out left a green fringe on the face, and the user asked: "did u cut it from a green screen? ... cut from same background ... dont cut from green screen" (8x purple hero, 2026-11-08). Generate the subject on the scene's own background, use that whole picture as the backdrop, and lay a copy masked by a segmentation model (rembg isnet-general-use in a scratch uv venv) in front for depth. The two layers show identical pixels, so the mask edge can never fringe. 3D heroes also get pointer reactions (lean toward the cursor, lift the hovered object, slow the motion under it).
- **Glass edges bleed, they never cut; photos in glass fill and fade.** A hard white rim stroke on coded glass panels drew "front edges are too sharp instead of softly bleeding and these full images can u zoom in and make them bleed into the edges as well?" (8x purple hero, 2026-11-08). Light the edge with a blurred inner band, feather the whole face (canvas `destination-in` with a blurred rounded rect), and draw photos edge to edge zoomed about 1.2x with a wide feather so they dissolve into the frost. Charts on these panels follow the brand's fine-dot rules (dot field under the line fading to the base, end circle and figure in Archivo, one colour).
- **A 3D hero carries into the next section on one scroll clock.** For "How a campaign runs" (8x purple, 2026-11-08: "lets really perfect each and every transition"), the stage pins in a tall track; the 3D loop smooths scroll and writes `--h`/`--s` on the stage, and CSS reads them (opacity and translate only), so the glass, the words and the cards share one clock. Story panels peel off the ring in order on an arc into a wheel-like stack; each step rests (smoothstep plateau) before gliding on; a finished panel is gone before it reaches the stepper and the next one only shows where it cannot sit behind words (hidden on phones). The background plate behind a moving subject is fitted from its own background so no outline of them can ever show. Measure frame rate on the real GPU (headless Chromium with `--use-angle=d3d11`), since the app pane throttles to 0.5 fps whenever its window is hidden.
- **Creator cards are physical: a glass slab with rounded edges, the portrait set into its face.** Given a reference creator card and "give it the 3d effects ... curve the edges around the cuboid to make it seem like a real 3d card" (8x purple, 2026-11-08): stack ~18 one-pixel layers behind the face, each inset along a quarter-circle profile so the slab's edge curves at front and back, light the layers from near white to the ground colour, inset the photo in a glass rim, lean each card by its column at rest and toward the pointer on hover, add a pointer sheen. Frame portraits so the face sits between the top chip and the name, as on the reference: crop the generated portrait's empty headroom. Spacing on a ring of floating panels is by width, never by count ("sometimes these overlap fix").
- **A dashboard on a landing page carries faces, banners and moving data.** Asked to build a calm reference dashboard: "make it more visual with like campaign banners/creators on it ... and the reports dots should be like flowing around" (8x purple, 2026-11-08). Put the campaign's banner and the people on it, let share-of-total be their photos, and animate the dot charts on canvases that stop off screen.
- **Generate photos at 4K and size them for how they are cropped.** 1K Gemini renders at 560 to 928px drew "please use high quality images, these are really bad" (8x purple, 2026-11-08). Render at 4K, save the web copy at 1400 to 2560px, and raise next/image quality to 90. A wide photo cropped into a tall card fills its height, so its `sizes` must be the width it is drawn at, not the card's width. When a stack of layers paints an image behind a card, give them a tiny copy, not the full file.
- **Photos are already there when you scroll to them.** "could u silently load it in the background, and also use web p and optimize everything" (8x purple, 2026-11-08). After the page settles, flip its own lazy images to eager a few at a time (components/image-preload.tsx), keep every asset WebP, and load three.js after the page.
- **A control never sits on something that moves.** A range slider on a card that tilted toward the pointer drew "not able to drag this". Anything you hold has strength 0, and a slider follows the pointer with pointer capture from anywhere on its bar.
- **A person on a card keeps their whole face, and no text crosses it.** A tall portrait zoomed into a wide login card, with a dark fade and the name over his mouth, drew "u think this looks good?" (8x purple, 2026-11-09). Render the shot for the frame it sits in, with the face on one side and clean space for the words on the other, and look at every screenshot before shipping it.
- **Merch is judged against streetwear, not other tech companies.** Three rounds of 8x merch (logo on blanks, aura dyes and knits, halftone and data prints) were "too simple", "still looks simple and plain", "doesn't feel thought out"; a ten-reference page of tech-company stores (Shopify Supply, PostHog, Figma, Perplexity, Teenage Engineering, OpenAI Supply Co.) got "they all look boring" (8x merch, 2026-11-12). For merch, research loud streetwear, football kits, racing jackets, tour merch and fashion lookbooks (Palace, Corteiz, Denim Tears, Gallery Dept, Hellstar, HUMAN MADE, ALD), and Google Images grids of real lookbooks are a fast, visual source. A drop needs one idea every piece answers, not a logo on a blank.
  Then a round of loud streetwear references (Palace kit, racing jackets, Corteiz, Hellstar, HUMAN MADE) got "not close to our brand identity at all" (same day). Loud is not the fix on its own: for a branded drop, start from the brand book's signatures (for 8x: the aura, fine dots, Archivo statements with one gradient word, B&W photos with one colour, human powered) and find garment techniques that carry them (aura spray-dyes and knits, heat-reactive fabric, dot fields like LV x Kusama, reflective ink). Each reference must name the signature it carries.
  The brand-led pick (aura spray-dye per vertical) then got "focusing too much on the color stuff ... we want to represent humans", "not for verticals, try for all 8x" and "main clothes either black or white". For 8x the subject is people (crowds, blurred figures, dot figures), colour is only how they are drawn, the range is one masterbrand range, and the cloth is black or white.
  Corporate merch (Dec 4): eight company-issue hoodies landed; picks were the back yoke of eight dotted colleagues and the zip. The back line became "HUMAN ORCHESTRATION." (not HUMAN POWERED., no "ONE TEAM."). A moulded rubber logo patch got "dont like this would rather have it printed on fabric": put the logo straight on the cloth (print or embroidery), no patches or badges.
  A motif that wraps a garment must obey one rule everywhere (Dec 4, the HUMAN ORCHESTRATION. thread hoodie): threads drawn freely on front and back drew "the path doesnt make sense from front to back", and threads held by hands on the front but ending in square anchors on the back drew "pick a struggle". Draw front and back as one flat pattern (front | back, side seams shared) so every line leaves one panel exactly where it enters the next, and give every line end the same treatment.
  "Mahoraga pinterest" means run the ten-reference page from Pinterest in their Chrome (they are signed in): search several phrasings, read the grid by screenshot, take a pin's image URL with elementFromPoint (i.pinimg.com serves /originals/ and /736x/ without sign-in), and fetch with Python. JS return values truncate at about 1 KB, so never try to export the whole grid through a script result.

- **A reference sets the vibe, not the page.** On Hemanya's about-me poster (2026-11-17) a brief relayed through the
  coordinator said to "match the layout" and write a rhyming poem; I copied the reference's layout, title treatment and
  verses and got "bro u literally copied my refernce.. and i told u not to make a poem". Take mood, palette and
  rendering from a reference; make the layout, background and type your own. Never add a format (poem, verses) the
  user did not ask for in their own words, and check a relayed brief against the user's actual message.

- **"Look at 8x.life" for section-to-section motion means pinned scenes, not reveals.** Pipo's first build (a good hero, then sections that only faded and rose in) drew "only the hero section is somewhat better the other sections not so much ... check 8x.life ... section to section oours looks bland" (Pipo landing, 2026-11-27). What 8x.life does: the next ground rises over the hero as a curved horizon while the hero holds and sinks back; statements pin and their words light grey to white as you scroll, with a ring or brackets drawn round the key words; a word wheel rolls past a fixed phrase; one object grows into the next scene; the ground swings light to dark and back through those curves. Give every section one of these moves, driven by scroll (motion useScroll for pinned scenes, CSS view timelines for the rest).
- **Any overlay that flashes on a still must be diff-checked against it.** A Gemini "eyes closed" frame cropped as a blink patch sat a few pixels off the plate and flashed a mismatched rectangle every five seconds: "there seems to be some sort of flickering in the landing page" (Pipo, 2026-11-27). Measure the patch against the base before shipping (mean difference outside the changed part should be near zero); build it by painting the old feature out of the base (harmonic fill) and laying only the new strokes on top.
- **A landing is pictures with a headline, not paragraphs.** "i dont like so much text evberywhere", then on two all-text scenes (a statement whose words light up, a rolling word wheel): "in 2nd and 3rd section they can be different ... more visual" (Pipo, 2026-11-27). Cut eyebrows, captions, sub-lines and FAQs; a section is one short headline and a picture; turn lists into short chips. A scroll scene that is only type (even an 8x.life-style one) still reads as text: carry the same beat with generated art (the mascot over a night city, postcards from each market).

- **"Very subtle" hero motion for a mascot is a layer, not a video.** Asked for a hero loop ("dont over do it tho v subtle it needs to be preimum", Pipo, 2026-11-27), five Gemini Omni takes with the still as first and last frame all made the bird flap, turn and re-pose, and rippled the plain sky, even when told "keeps exactly the same pose ... does not flap". Instead split the plate into the empty sky (generated with the subject removed) and the subject on the same feathered mask it was composed with, then float the subject a few pixels in CSS (0.8% over 7s) with the blink riding on it. Pixel-identical to the still at rest, compositor-only, no download.
- **A swapped-in blink frame reads as a flicker.** Even aligned to the pixel, a closed-eye patch cut in for 120ms every five seconds drew "in the background its flickering with a birds eye close image" (Pipo, 2026-11-27). Don't fake a blink with a still swap; leave the mascot's eyes alone unless the blink is real animation (a rigged or 3D character).
- **Know the repo's deploy path before "fixing" a deploy.** On 8xsocial repos MOAD deploys main itself; a red Vercel check on a merge commit authored by Nikky's Gmail is noise. Opening a redeploy PR drew "bro it auto deploys from moad dont u know that? merge.." (Pipo, 2026-11-27). Merge, then check the live domain.
- **A scroll gimmick that fills the screen with stock-like photos reads cheap.** Pipo's night scene became full-screen city photos changing under the mascot; Nikky: "i dont like the second section at all looks cheap, do like a globe at the right side and pipo revloving around it and dropping the messages and some text on the left side" (2026-11-27). A classic split (short text left, one crafted object right) with the mascot doing its job on the object beat three rounds of scene theatrics. Build the object properly: the globe is a small WebGL shader on an equirectangular map, the orbit and drops are CSS on one clock.
