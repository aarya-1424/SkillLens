# SkillLens: The Complete Learning Guide

**Everything about how this project was built, why it was built that way, and how to explain it.**

Version 1.0 · Written 30 November 2026 · For Aarya Kapoor

---

## How to use this guide

This guide is written so that you can read it on your own and come away able to explain SkillLens to anyone: an interviewer, a coach, an investor, or another developer.

It has eight parts:

| Part | What it covers | Read it when |
|---|---|---|
| 1 | The product: what it is, who it is for | First. Everything else sits on this. |
| 2 | The big picture: how the pieces connect | Second. Gives you the map. |
| 3 | Phase by phase: how each piece was built | The main part. Take it slowly. |
| 4 | The concepts explained | Whenever a word in Part 3 is new to you. |
| 5 | The decisions and why we made them | Before an interview. This is what gets you hired. |
| 6 | The mistakes and what they taught | Before an interview. Honest stories beat perfect ones. |
| 7 | Interview questions and answers | The day before an interview. |
| 8 | The numbers to remember | The morning of an interview. |

**A note on honesty.** Nothing in this guide is exaggerated. If something is unfinished, it says so. If a number has a limit, it says so. In an interview, the person who says "we have not tested that yet, here is how I plan to" is trusted more than the person who claims everything works perfectly.

---

# PART 1 · THE PRODUCT

## 1.1 What SkillLens is, in one sentence

SkillLens watches a short video of someone playing sport and tells them, in plain English, what their body is doing wrong and how to fix it.

## 1.2 The problem it solves

A good coach costs money. In India, personal coaching or a serious academy is out of reach for most families. So millions of young players train hard, alone, with nobody watching their technique.

The result is two kinds of harm:

1. **A plateau.** They repeat the same mistake for years. Effort goes in; improvement does not come out.
2. **An injury.** Many sports injuries are not accidents. They are a bad movement pattern repeated thousands of times. A bowler who leans too far to the side hurts their lower back. A runner whose hip drops on landing gets knee pain.

Nobody tells them, because the person who could tell them costs more than their family can pay.

## 1.3 Who it is for

- **First: players with no coach.** School players, club players, people training alone with a phone. This is the mission.
- **Second: coaches and academies.** A coach can see their whole squad between sessions and know who needs help, without watching 20 videos.

## 1.4 What a player actually gets

1. A **score out of 100** for their technique in that movement.
2. **Each mistake named and explained**, with how far off they are and what to change.
3. An **injury risk level** (Low, Medium or High) with the reasons.
4. **Exercises** that fix each specific mistake.
5. A **7-day training plan** built from their report and their own answers (training days, fitness, any pain).
6. **Progress tracking**: their score over time, and a side-by-side comparison of any two reports.

## 1.5 Where it came from

The first version was a prototype built in a sports hackathon at IIT Roorkee, which the team won. The prototype proved the idea was interesting. It did not do the hard parts: it had five hard-coded joint checks and the scores were sample values.

Everything described in this guide is the rebuild: a real measurement model, real body tracking, a real scoring engine, a real database, and a live deployment.

---

# PART 2 · THE BIG PICTURE

## 2.1 The three pieces

SkillLens is made of three separate things that talk to each other:

| Piece | Where it runs | What it does |
|---|---|---|
| **Frontend** | In the user's browser (phone or laptop) | Shows every screen. Also does the body tracking. |
| **Backend** | On a server (Render, in Singapore) | Scores the movement, stores reports, builds plans, answers questions. |
| **Database and sign-in** | Supabase (a hosted Postgres service) | Keeps the saved reports and handles Google sign-in. |

A fourth piece, **Groq**, is an outside AI service the backend calls for two optional features (the written summary and Ask Coach). Everything else works without it.

## 2.2 The journey of one video, step by step

This is the single most important thing to understand. If you can explain this, you can explain SkillLens.

**Step 1 — The player picks a sport and films a movement.**
They see filming instructions first: where to stand, which side, how many repetitions. A clear video is what makes a good report.

**Step 2 — The browser tracks the body.**
The video is loaded into the page. A Google library called **MediaPipe Pose** looks at the video frame by frame and finds 33 points on the body: shoulders, elbows, wrists, hips, knees, ankles, and so on. Each point comes back as an x and y position plus a confidence number.

**This happens on the player's own device. The video is never uploaded anywhere.**

**Step 3 — The browser splits the clip into repetitions.**
If the clip has three smashes in it, we find the three moments where the hand is at its highest and cut the clip into three windows, one per smash.

**Step 4 — The browser turns body points into measurements.**
A point by itself means nothing. We turn the points into the numbers a coach would care about: "the elbow is at 115 degrees at the moment of contact", "the hips turned 13 milliseconds before the shoulders", "the arm was moving at 785 degrees per second".

**Step 5 — The measurements go to the server.**
Only the final numbers travel. Not the video. Not even the 33 points. Just a small list like `{"badminton-smash.extension": 147, "badminton-smash.arm_speed": 785, ...}`.

**Step 6 — The server scores it.**
Each measurement is compared with a target range for that check. Inside the range scores 100. Outside it, the score slides down. The checks are weighted (some matter more), and the weighted average is the final score out of 100.

**Step 7 — The server turns numbers into words.**
This is the part that makes it a coach rather than a calculator. For each check that is out of range, the server picks the right coaching sentence, works out how far off the player is, and puts it in plain English.

**Step 8 — The server picks the exercises and builds the plan.**
Every way a check can go wrong is linked to drills that fix it. The weekly plan is built from the report plus the player's own profile.

**Step 9 — The report is saved and shown.**
If the player is signed in, the report is saved so it becomes a point on their progress chart. The video is not saved. Only the measurements and the exact words shown at the time.

## 2.3 A picture of the flow

```
  PLAYER'S PHONE OR LAPTOP                    SERVER (Render)              SUPABASE
  ┌──────────────────────────┐               ┌──────────────────┐        ┌───────────┐
  │ 1. Film the movement     │               │                  │        │           │
  │ 2. MediaPipe finds 33    │               │ 6. Score it      │        │ Reports   │
  │    body points per frame │  measurements │ 7. Turn numbers  │  save  │ Profiles  │
  │ 3. Split into reps       │ ────────────► │    into words    │ ─────► │ Teams     │
  │ 4. Work out the angles,  │   (a small    │ 8. Pick drills   │        │ Messages  │
  │    timings and speeds    │    JSON list) │    and the plan  │        │           │
  │                          │ ◄──────────── │                  │ ◄───── │           │
  │ 9. Show the report       │    the report │                  │        │           │
  └──────────────────────────┘               └──────────────────┘        └───────────┘
         video stays here                            │
         and is never uploaded                       │ optional
                                                     ▼
                                              ┌──────────────┐
                                              │  Groq (AI)   │
                                              │  summary and │
                                              │  Ask Coach   │
                                              └──────────────┘
```

## 2.4 Why the split is like this

**Why is the tracking in the browser and not on the server?**

Three reasons, and you should know all three:

1. **Privacy.** Video of a child doing sport is sensitive. If we never receive it, we can never lose it, leak it, or be asked to hand it over. This is the strongest privacy promise a product like this can make, and it is true by design rather than by policy.
2. **Cost.** Video uploads and server-side video processing are expensive. Our hosting is free. If every user uploaded a 15-second video, we would be paying for bandwidth, storage and processing from the first hundred users.
3. **Speed.** No upload wait. On a slow connection, uploading a 20 MB video takes longer than analysing it locally.

**Why is the scoring on the server and not in the browser?**

1. **The rules stay ours.** The target ranges, weights and coaching lines are the product. In the browser, anyone could read them.
2. **One version for everyone.** Change a target range on the server and every user gets the new behaviour immediately, with no app update.
3. **It is where the data lives.** The report has to be saved, compared with past reports, and shared with a coach. That all belongs where the database is.

---

# PART 3 · PHASE BY PHASE

Each phase below follows the same shape: **what we built → why → how it works → what to remember.**

---

## PHASE 1 · The foundation

### What we built
An empty but complete skeleton: a React website, a FastAPI server, a repository with both inside it, and automatic deployment so that anything merged goes live.

### Why this first
Many projects are built for months and then fail at deployment. We did the reverse: we deployed an almost-empty app on day one, so that "it works on my computer" was never a thing we had to say. Every feature after that went live the day it was finished.

### How it works

**The repository is a monorepo.** One Git repository holds both halves:

```
skilllens/
├── frontend/     the website
├── backend/      the API server
├── docs/         this guide, diagrams
└── README.md
```

A monorepo means one place to look, one history, and a single change can touch both sides at once (for example, adding a field to the API and using it on screen in the same commit).

**The frontend stack:**

| Tool | What it does | Why we chose it |
|---|---|---|
| **React** | Builds the screens out of reusable pieces called components | The most widely used; huge amount of help available |
| **JavaScript (JSX)** | The language | Chosen over TypeScript to keep it simple to read and change |
| **Vite** | Runs the dev server and packages the site for the web | Very fast; the page updates the instant you save a file |
| **Tailwind CSS** | Styling, written directly on the elements | No separate stylesheet to keep in sync; the design stays consistent |
| **React Router** | Decides which screen shows for which web address | The standard way to have pages in a React app |
| **axios** | Sends requests to our server | Simpler than the browser's built-in fetch for our needs |
| **Recharts** | Draws the progress charts | Works naturally with React |

**The backend stack:**

| Tool | What it does | Why we chose it |
|---|---|---|
| **Python** | The language | Best language for anything involving data and maths |
| **FastAPI** | Builds the API: turns web requests into Python functions | Fast, modern, and writes its own documentation automatically |
| **Pydantic** | Checks that incoming data is the right shape | Catches bad data at the door instead of deep inside the code |
| **SQLAlchemy** | Talks to the database using Python objects instead of raw SQL | Safer and easier to read than writing SQL by hand |
| **Alembic** | Changes the database shape safely as the app grows | Lets you add a column to a live database without losing data |
| **pytest** | Runs the automated tests | The standard for Python |

### What to remember
- A **monorepo** is one repository holding several related projects.
- **Deploy on day one.** It turns deployment from a scary final step into a routine thing.
- We deliberately chose **JavaScript over TypeScript**, and you should be ready to defend that: this is a solo-built product where speed of change mattered more than compile-time type safety, and the shape of the data is checked on the server by Pydantic anyway.

---

## PHASE 2 · The measurement model

This is the heart of the product. Everything else serves it.

### What we built
A structured description of **what to measure** in each of 10 sports: 65 individual checks, each with a target range, a weight, and three coaching sentences.

### Why
The hackathon prototype had five hard-coded joint angles and sample scores. That is a demo, not a product. To actually help a player, you need to know what matters in that specific movement, what good looks like, and how to say it.

### How it works

Every movement (for example "badminton overhead smash") is a **Movement** object holding a list of **Metric** objects. Each metric is one check. Here is a real one, simplified:

```python
M("badminton-smash.extension",       # unique id
  Layer.JOINT,                        # which of the six layers
  How.ANGLE,                          # how to calculate it
  D,                                  # the unit: degrees
  "elbow",                            # which body area it scores
  "Reaching up to hit",               # the name the player sees
  "How high you reach when you hit the shuttle.",   # what it means
  ("{bowl}_shoulder", "{bowl}_elbow", "{bowl}_wrist"),  # the 3 body points
  "contact",                          # the moment in the clip to measure
  155, 180,                           # the target range, in degrees
  25,                                 # tolerance: how far out before 0
  20,                                 # weight: how much this matters
  cue_low="You hit the shuttle with a bent arm, so it does not go down
           sharply. Reach up and hit it with a straight arm.",
  cue_high="",                        # empty = being higher is not a fault
  cue_good="You hit the shuttle with a straight arm, as high as you can reach.")
```

**The six layers.** This is the part that makes SkillLens more than an angle calculator, and it is worth memorising:

| Layer | What it measures | Example |
|---|---|---|
| 1 | **Joint angles** | How bent is the elbow at contact |
| 2 | **Body parts against vertical** | How far the trunk leans at release |
| 3 | **Distances and positions** | How far the knee travels past the toe |
| 4 | **Left–right balance** | Is one leg doing more work than the other |
| 5 | **Timing and order** | Do the hips turn before the shoulders |
| 6 | **Power and speed** | How fast is the arm moving at contact |

Most free apps stop at layer 1. **Layers 4, 5 and 6 are the commercial value**: imbalance, sequencing and power are what physiotherapists and academies actually pay to measure. If an interviewer asks what makes this more than a toy, this is the answer.

**The three coaching lines.** Every metric carries `cue_low`, `cue_high` and `cue_good`. A player never sees a bare number. They see which way to change, by how much, and a sentence explaining why it matters.

**Open-ended bands.** If `cue_low` is empty, being below the range is not a fault and scores 100. This is how we handle things where "more is fine": you cannot have too fast an arm, and perfect left–right symmetry is zero.

**Weights.** Each movement's weights add up to 100. In the badminton smash, "Reaching up to hit" is worth 20 and "Knee bend before you jump" is worth 14, because reaching high matters more to the shot.

**Honesty built into the data.** Every metric is marked `verified=False` until a qualified coach signs it off. The app shows a notice on every report built from unverified targets. This is deliberate: the ranges come from published coaching material and general sports-science reading, not from a coach we hired, and the product says so rather than pretending otherwise.

### What to remember
- **65 checks, 10 sports, 6 layers.**
- Two sports were deliberately rejected: **swimming** (unsafe to film in water) and **judo** (two grappling bodies break single-person pose tracking). Knowing what you cannot do is as important as knowing what you can.
- The data lives in `backend/app/movements/library.py`. It is just Python data, not a database table, because it is the product's logic rather than user content, and it should be version-controlled and reviewed like code.

---

## PHASE 3 · Body tracking

### What we built
The part that turns a video into 33 body points per frame, running entirely inside the browser.

### Why in the browser
See section 2.4. Privacy, cost and speed.

### How it works

We use **MediaPipe Pose**, a free library from Google. It is a pre-trained machine-learning model that finds a human body in an image and returns 33 landmarks: nose, both shoulders, both elbows, both wrists, both hips, both knees, both ankles, and so on. Each landmark has an `x`, a `y` (as a share of the picture width and height, so 0.5 is the middle), and a `visibility` score from 0 to 1.

**Three decisions inside this that matter:**

**1. We step through the video; we do not play it.**

```js
for (let k = 0; k * step < duration; k += 1) {
  await seek(video, start + k * step);   // jump to an exact time
  const result = landmarker.detect(video);
  ...
}
```

A playing video drops frames on a slow phone. Stepping to an exact time and waiting for that frame means the same video always produces the same frames, on any device.

**2. We sample at 15 frames per second.**

Enough detail for technique, and kind to slow phones. A 15-second clip gives us 225 frames to work with.

**3. We use IMAGE mode, not VIDEO mode.**

This one is worth telling as a story in an interview. MediaPipe has a VIDEO mode that carries tracking information from one frame to the next, which makes the skeleton look smoother. We used it first. Then we found that **the same video analysed twice gave different scores**, because the tracking state carried over from whatever was analysed before.

The whole product rests on the promise that a score change means a technique change. So we switched to IMAGE mode, where every frame is treated as a fresh picture with no memory. The skeleton is very slightly less smooth. The scores are identical every time.

```js
runningMode: 'IMAGE',   // deliberately, not 'VIDEO'
```

**Confidence.** We also track how clearly we could see the body, by averaging the visibility of the torso and leg landmarks. If it is low, the report shows a warning telling the player to film again from the side, further back, in better light. If a specific body part was never visible, we skip that check rather than guessing, and the report says how many checks were skipped.

### What to remember
- **33 landmarks**, x/y/visibility, from MediaPipe Pose (the "lite" model, for speed).
- **IMAGE mode, 15 fps, stepped not played** — all three for the same reason: the same video must always give the same answer.
- We never guess a missing measurement. Skipping and saying so beats inventing a number.

---

## PHASE 4 · From body points to measurements

### What we built
The code that turns 33 dots per frame into the numbers a coach cares about.

### Why it is harder than it sounds
A metric says "measure the elbow at contact". That needs three separate things:

1. Which three body points make that angle (and for which arm).
2. Which frame is "contact".
3. The actual geometry.

### How it works

**Handedness.** A right-handed bowler's bowling arm is their right. A left-footed player kicks with their left. The metric definitions use placeholders: `{bowl}_shoulder` means "the shoulder of the arm that does the work" and `{lead}_knee` means "the knee of the leading leg". The player's profile tells us their dominant hand and foot, and those placeholders are filled in at measurement time. If we have no profile, we work it out from the video by seeing which side moves more.

**Finding the key moment.** Each metric names a moment: `contact`, `release`, `foot_strike`, `lowest`, `highest`, `trophy` (the loaded position before a swing), or `whole_clip`. Each of these is found from the landmark data itself. For example, `highest` is the frame where the hitting wrist is at its smallest y value (y grows downwards on a screen, so smaller y is higher up).

**The geometry.** Three kinds of calculation cover almost everything:

- **An angle at a joint**: three points, A-B-C. The angle at B. This is the angle between the vector B→A and the vector B→C, found with the dot product.
- **An angle against vertical**: two points making a line, compared with a straight-up line.
- **A distance**: the gap between two points, expressed as a share of the person's height so that it works for a tall adult and a small child alike.

For layers 5 and 6 there are two more:

- **Timing** (layer 5): find the frame where the hip line is turning fastest, and the frame where the shoulder line is turning fastest, and report the gap between them in milliseconds.
- **Speed** (layer 6): how many degrees the limb rotated between two frames, divided by the time between them, giving degrees per second.

### What to remember
- Distances are expressed **as a percentage of body height**, so the same target works for everyone.
- The hardest part was not the maths. It was **deciding which frame to measure**, because a smash measured a tenth of a second late is a completely different number.

---

## PHASE 5 · Splitting the clip into repetitions

### What we built
Code that finds each separate repetition in a clip and scores them individually.

### Why
A player films three squats, not one. If we measured the whole clip as a single movement, the numbers would be a meaningless average across three different attempts. Worse, the score would depend on how many reps they happened to film.

### How it works

**One signal per movement.** Each movement has one simple thing that peaks once per repetition:

| Movement | The signal |
|---|---|
| Badminton smash, tennis serve, cricket bowling, volleyball spike, basketball shot, baseball pitch | The hitting hand at its highest |
| Gym squat | The hips at their lowest |
| Football kick | The fastest ankle movement |
| Running, cycling | None — they are continuous, so we never split them |

**Finding the peaks.** We take that signal across the whole clip, fill in short gaps, smooth it slightly, and then look for local maximums: points that are higher than everything within a certain window either side.

**Ignoring fake peaks.** A player walking back to their mark, or doing a practice swing at half height, creates small peaks. We require two things of a real repetition:
- It must rise clearly above its surroundings (prominence of at least 45% of the full range).
- It must reach at least 60% of the height of the biggest peak in the clip.

**The fixed-window rule.** This is the important one, and it came out of a bug.

Originally we cut the clip at the midpoint between peaks and measured each piece. That meant a rep with a long pause after it got a longer window than a rep immediately followed by another. **The same movement scored differently depending on what happened around it.**

Now every rep is measured over the **same fixed window** around its peak: a set number of seconds before and after, trimmed so that windows never overlap. Three identical reps now get three identical scores, and one rep filmed alone scores the same as that rep inside a longer clip.

```js
const WINDOW_S = { 'gym-squat': [1.2, 1.2], 'football-instep-kick': [1.0, 0.6] };
const DEFAULT_WINDOW_S = [1.2, 0.8];   // 1.2s before the peak, 0.8s after
```

**Which rep becomes the report?** The **typical** one — the rep with the middle score, not the best. A report built on your luckiest rep is flattering and useless. The app also shows every rep's score, so the player can see their best and their worst, and how much they vary. If the spread is large, the report tells them to work on doing it the same way every time, which is itself coaching.

### What to remember
- **Fixed windows, not variable ones.** Consistency beats precision when you are measuring change over time.
- **The typical rep, not the best.** Honest beats flattering.
- A maximum of 8 reps are scored from one clip.
---

## PHASE 6 · The scoring engine

### What we built
The server-side code that turns measurements into a score, a grade, an injury risk, and the words a player reads.

### Why it is rule-based and not AI
This is the single most important technical decision in the project, and the one most worth being able to defend.

An AI model given a video and asked "score this smash" would give a different answer each time, could not explain itself, and could not be checked. SkillLens's entire value is that **a change in score means a change in technique**. That requires the scoring to be deterministic: the same input always gives exactly the same output.

So the engine is **rules, not a model**. The AI is used only for two optional extras (a written summary and answering questions), and if the AI is down, scores, risk, drills and plans all still work.

### How it works

**Scoring one check.**

```python
def score_value(metric, value):
    if metric.ideal_min <= value <= metric.ideal_max:
        return 100.0                 # inside the target range
    if value < metric.ideal_min:
        if _open_low(metric):        # no cue for "too low" = not a fault
            return 100.0
        miss = metric.ideal_min - value
    else:
        ...
    # outside: slide from 100 down to 0 across the tolerance
```

Inside the target range scores 100. Outside, the score slides down to 0 across the tolerance distance. If one side has no coaching cue, that side is open-ended and costs nothing.

**Scoring the whole movement.**

```python
weighted += score * metric.weight
weight_total += metric.weight
...
out.total = round(weighted / weight_total, 1)
```

It is a **weighted average**. The important subtlety: `weight_total` only counts the checks we could actually measure. If two checks were skipped because a body part was not visible, the remaining weights are shared out again so the total is still out of 100 and still fair.

**Turning numbers into words.** Each out-of-range check produces:

- A **size word** based on how far out it is, scaled to the unit. For degrees: under 5° is "a touch", under 12° is "a little", under 25° is "noticeably", beyond that is "a lot". The same idea with different thresholds for milliseconds, centimetres, percent and degrees-per-second.
- A **headline** the player reads first: "Small change needed: 10° away from the target."
- The **coaching sentence** for that direction, straight from the library.
- A **gauge**: the target zone, where the player actually is, and which way to move, which the screen draws as a bar.

**Severity and injury risk.** Each check gets a severity from its score: 85+ is "none", 65+ is "minor", 40+ is "major", below that "critical". Then:

```python
out.injury_risk = ("High"   if criticals or majors >= 3
                   else "Medium" if majors or criticals
                   else "Low")
```

Injury risk is **derived from the technique faults**, not guessed separately. That is why the report can say "fix the mistakes below to lower this risk" and mean it literally.

**Grades.** 85+ Excellent, 70+ Good, 50+ Needs work, below Keep training.

### What to remember
- **Deterministic.** Same video, same score, always. This is the promise everything else rests on.
- **Weighted average with re-sharing** when checks are skipped.
- The AI never touches the score.

---

## PHASE 7 · The database and saved history

### What we built
Somewhere to keep profiles, reports, chat messages, teams and privacy records, so a player's progress survives beyond the page they are on.

### How it works

**The service.** Supabase, which gives a hosted PostgreSQL database and a sign-in system in one free account. Postgres is the standard serious relational database.

**The tool.** SQLAlchemy, an **ORM** (Object Relational Mapper). Instead of writing SQL strings by hand, you describe tables as Python classes and work with Python objects:

```python
class Analysis(Base):
    __tablename__ = "analyses"
    id: Mapped[str] = mapped_column(primary_key=True)
    user_id: Mapped[str] = mapped_column(index=True)
    movement_slug: Mapped[str]
    total: Mapped[float]
    ...
    metrics: Mapped[list["AnalysisMetric"]] = relationship(...)
```

This is safer (it blocks SQL injection by default), easier to read, and the database structure lives in version control with everything else.

**The tables.**

| Table | What it holds |
|---|---|
| `profiles` | One row per signed-in user |
| `athlete_profiles` | The setup questionnaire answers |
| `analyses` | One row per saved report |
| `analysis_metrics` | One row per check inside a report |
| `chat_messages` | Ask Coach conversations |
| `ai_cache` | Saved AI answers, so the same question is not paid for twice |
| `privacy_requests` | A log of data exports and deletion requests |
| `teams`, `team_members` | Coach squads and who has joined them |
| `assignments`, `assignment_done` | Drills a coach set, and who has ticked them off |

**Alembic and migrations.** When you add a column to a table in an app that is already live with real user data, you cannot just change the code — the live database still has the old shape. **Alembic** solves this: each change is written as a numbered migration file, and running `alembic upgrade head` applies any that have not run yet. Our deployment runs this automatically on every deploy, so the database shape and the code are never out of step. There are currently 7 migrations.

**The most important design decision: reports are stored flat.**

When we save a report, we save the **exact words and numbers shown at the time**, not a link to the current library. So `analysis_metrics` stores the metric's name, the value, the target label, the headline and the coaching sentence as they were on that day.

Why? Because the target ranges will change as coaches review them. If a report simply pointed at the library, improving a target range tomorrow would silently rewrite every report a player ever received. Their history would change under them. Storing flat means **an old report is a true record of what they were told**.

This also made the plain-English rewrite safe: new reports use the new words, old reports keep theirs.

**Every read is scoped by user.**

```python
select(Analysis).where(Analysis.user_id == user_id)
```

Every single database read includes the user filter. There is a test that deliberately tries to read another user's report and fails if it succeeds. In an interview, this is the right answer to "how do you stop one user seeing another's data".

**It degrades gracefully.** If the database is not configured, the app still analyses videos and shows reports; only the save-and-history endpoints return a clean "not available" response. The core product does not need an account.

### What to remember
- **ORM** = write Python objects, get SQL.
- **Migration** = a versioned, repeatable change to the database shape.
- **Flat storage of reports** so history is never rewritten.
- **Every query scoped by `user_id`**, with a test proving it.

---

## PHASE 8 · Sign-in and security

### What we built
Google sign-in, and a way for the server to know who is making a request.

### How it works

**The flow, in plain terms:**

1. The player clicks "Sign in with Google".
2. The browser sends them to Google. **We never see their password.**
3. Google asks them to approve sharing their name and email.
4. Google sends them back to our site with a code.
5. Supabase swaps that code for a **JWT** — a signed token that proves who they are.
6. From then on, the browser puts that token on every request to our server.

**What a JWT is.** A JSON Web Token is a small piece of text with three parts: who it is about, when it expires, and a cryptographic signature. The signature is the point: anyone can read a JWT, but only the issuer can create a valid one. So if the signature checks out, the claims inside it can be trusted.

**How our server checks it.** On every protected request:

```python
header = jwt.get_unverified_header(token)      # which key signed this?
key = next(k for k in _jwks() if k["kid"] == header["kid"])
claims = jwt.decode(token, key, algorithms=[alg], audience="authenticated")
```

The server fetches Supabase's **public signing keys (JWKS)** and uses them to verify the signature. Because these are public keys, **our backend never needs to hold a secret for this**. The keys are cached for an hour so we are not fetching them on every request.

If the token is missing, expired, or badly signed, the request is rejected before it reaches any of our code.

**PKCE.** The sign-in uses PKCE (Proof Key for Code Exchange), the modern standard for apps that run in a browser and therefore cannot keep a secret. It stops an attacker who intercepts the returned code from being able to use it.

**Published vs testing.** A Google OAuth app starts in "Testing" mode, where only emails you list by hand can sign in. Publishing it to "In production" opens it to anyone. We published before launch. Because SkillLens only asks for name and email (non-sensitive scopes), Google does not require a review.

### What to remember
- **We never see or store a password.** Google handles that.
- **JWT** = a signed token proving identity. **JWKS** = the public keys used to check the signature.
- The backend holds no secret for authentication, only public keys.

---

## PHASE 9 · The AI layer

### What we built
Two optional AI features: a short written summary on a report, and "Ask Coach", where a player can ask a question in their own words.

### The rule we set first
**The AI never decides a score.** It only explains numbers our engine already produced, and it only answers from our own checked library.

### How RAG works here

**RAG** stands for Retrieval-Augmented Generation. The idea: instead of letting the model answer from its own training (where it might invent something), you first **retrieve** the relevant pages from your own trusted material, then **generate** an answer from those pages alone.

Our retrieval is deliberately simple. Every one of the 65 metrics becomes a **passage**: the sport, the check name, what it means, the target range and all three coaching lines, joined into one block of text.

When a player asks a question:

1. Break the question into meaningful words (drop filler words like "the", "my", "how").
2. Score every passage by how many of those words it shares.
3. Rank, and take the top few.
4. Hand those passages to the model with strict instructions.

```python
COACH_SYSTEM = (
    "You are SkillLens's coaching assistant, talking to a young athlete in plain English. "
    "Answer ONLY from the library passages provided. If they do not cover the question, "
    "say plainly that SkillLens's library does not cover it yet and suggest they ask a "
    "qualified coach — do not fall back on your own sports knowledge. ..."
)
```

**The bug that shaped this.** Early on, a question about protein powder came back "grounded" in a badminton passage. The reason: the question and the passage shared one common filler word, and that was enough for the match to count.

The fix was to ignore words that appear in more than 30% of all passages:

```python
_TOO_COMMON = 0.30   # a word in more than this share of passages means nothing here
```

Now a question that shares nothing meaningful returns no passages, and the app tells the player honestly that the library does not cover it. **Saying "I don't know" is a feature, not a failure.**

**Caching.** Answers are cached by (question + library version). The same question is not paid for twice, and when the library changes, the version string changes and old answers retire automatically.

**Privacy inside the AI.** The player's name, email and exact age are never sent. Only their age group, level and goal, so the advice can be fitted to them. A player can switch AI off entirely in the privacy centre.

**The provider.** We call Groq, which runs Llama 3.3 70B. It is fast and has a free tier. The code is written against the OpenAI-compatible API format, so swapping providers means changing an environment variable, not rewriting code. If all providers are down, the report is still complete; only the written summary is missing, and the page says so.

### What to remember
- **RAG = retrieve first, then generate.** It is how you stop a model inventing facts.
- Our retrieval is **word overlap with a common-word ceiling** — simple, fast, no embedding service needed. Meaning-based (vector) search is the upgrade once the written library is bigger.
- **The AI is optional everywhere.** Nothing core depends on it.

---

## PHASE 10 · Drills and the weekly plan

### What we built
A library of 57 exercises, each linked to the specific mistakes it fixes, and a 7-day plan generator.

### How the drills work

Each drill lists **which checks it fixes and in which direction**:

```python
fixes=[("badminton-smash.elbow_cock", "high")]
```

That means: use this drill when the "elbow before you swing" check is too high. A drill can fix several checks, and `"any"` means it helps whichever way the check is wrong.

A test enforces that **every check has at least one drill for every way it can go wrong**. So a player can never be told "this is wrong" without also being told how to fix it.

Each drill also lists `loads` — which body areas it puts work through (shoulder, knee, back). This matters for the plan.

### How the weekly plan works

The plan is **rule-based**, built from the player's latest report plus their profile answers:

1. **How many days?** From their stated training days, adjusted down if they are coming back from injury or if pain stops them training. If they said 7, we make it 6, because every athlete needs a rest day, and the plan says why.
2. **Which drills?** The ones that fix their actual worst checks, from their actual report.
3. **What to avoid?** If they reported a sore shoulder, drills that load the shoulder are flagged with a caution, or left out.
4. **The shape of the week:** technique days, strength days, a rest day, and one day that says "film your next video" so the loop keeps going.
5. **Safety first.** If they said pain stops them training, the plan opens by telling them to see a doctor or physiotherapist before training hard, and only includes gentle work.

### What to remember
- Drills are **mapped to faults**, not a generic list.
- The plan is **rules, not AI** — same reason as the scoring.
- The plan reads the player's **pain and injury answers** and changes because of them. That is the difference between a plan and a template.

---

## PHASE 11 · Progress, comparison and alerts

### What we built
Three ways of showing change over time.

**Progress.** A chart of score over time for one movement, plus "most improved" and "work on next" worked out check by check across reports.

**Compare.** Pick any two reports and see them side by side: the two scores, the biggest gains, anything that got worse, and a row for every single check with then, now, and the difference.

**Smart alerts.** The server looks at the last three reports for a movement and decides which of three things is happening:

| Alert | When | What it says |
|---|---|---|
| **Improving** | Each report better than the last | Keep going |
| **Not improving** | All three within 3 points of each other, and under 85 | Names the one check holding them back, with drills |
| **Score going down** | Latest is 5+ points below the best of the previous two | Explains the usual causes and names the check that dropped most |

The plateau alert is the most useful one in the product. A player stuck at 65 for three weeks does not need encouragement; they need to be told exactly which single thing to work on. That is what a coach does.

### What to remember
- All of this comes from **saved reports**, which is why the flat storage decision in Phase 7 matters.
- The alerts needed **three reports minimum** before they say anything. Two points is not a trend.

---

## PHASE 12 · Coach teams, with consent

### What we built
A coach can create a team, players join with an 8-letter code, and the coach then sees the squad: every player's latest score, who is improving, who is at risk, sorted weakest first. The coach can set drills for one player or the whole team, and see who has ticked them off.

### The part that matters: consent

A coach seeing a child's injury data is exactly the kind of feature that goes wrong if you build it carelessly. So:

- A player **joins**; a coach cannot add them.
- Before joining, the player is shown **exactly what the coach will be able to see**, and must agree.
- The player can **leave at any time**, and the coach immediately loses access.
- Under-18s need a parent or guardian's agreement.

In the code, every coach-side read checks that a current, consented membership exists. Leaving a team does not delete the player's reports; it removes the coach's access to them.

### What to remember
- **The player grants access, not the coach.** This is the principle, and it drives the whole design.
- "Weakest first" is a small decision with a big effect: it points the coach's limited attention at who needs it most.

---

## PHASE 13 · Privacy, consent and the law

### What we built
A privacy centre where a player can download everything we hold, pause AI, or delete their account; plus a Terms of Service and a Privacy Policy written to match what the code actually does.

### How it works

| Feature | What happens |
|---|---|
| **Export my data** | Builds a file with every profile field, report, check and message |
| **Pause AI** | Turns off the written summary and Ask Coach for that user |
| **Delete my account** | Marks the account for deletion; it is fully removed after 30 days |
| **Request log** | Every export and deletion request is recorded with its date |

**The 30-day window** exists so an accidental deletion can be undone, which is both kinder and standard practice.

**Under-18s.** The setup questionnaire asks for birth month and year (never the exact day — we only need the age). If the player is under 18, a parent or guardian's email is needed and nothing is saved until it is confirmed. This enforcement switches on only when email sending is configured, so the product stays honest about what it can actually do today.

**The policy matches the code.** This sounds obvious and is routinely got wrong. Our privacy policy says the video never leaves the device, because the code never uploads it. It says no advertising or analytics cookies, because there are none. Everything claimed is something you could verify by reading the source.

### What to remember
- **Privacy by design** means the architecture makes the promise true, rather than a policy document promising it.
- Deletion is **soft for 30 days, then permanent.**

---

## PHASE 14 · The profile questionnaire

### What we built
A five-step setup: about you, your sport, your body, your goal, your consent.

### Why it exists
The same elbow angle means different things for a 14-year-old beginner and a 25-year-old state player. Without a profile, the advice is generic.

### The design rule: every question says why

Under each question is a line explaining why we ask:

- *Weight*: "Your weight changes how hard your joints work. Nobody else sees it."
- *Birth month and year*: "Young bodies are still growing, so we adjust advice and safety checks to your age. We never ask the exact day."

This is a privacy practice and a trust practice at once. A form that explains itself gets honest answers; a form that just demands data gets abandoned or lied to.

### What the answers actually change
- **Dominant hand and foot** → which side we measure.
- **Age** → whether guardian consent is needed, and how cautious the advice is.
- **Level and years playing** → how advanced the coaching language is.
- **Training days and fitness** → the shape of the weekly plan.
- **Pain and past injuries** → drills avoided or flagged, and a warning to see a professional.
- **Goal and goal date** → what the report and plan put first.

### What to remember
- Nothing is asked that is not used. If you cannot name what a field changes, do not ask for it.
---

## PHASE 15 · The look

### What we built
A design system called VITAL: crimson on bone and charcoal, rounded shapes, and a glass effect.

### The rules
- **One accent colour**: crimson (`#d7282f`). Not blue. Every sports app is blue; being bone-and-crimson makes SkillLens recognisable in a feed.
- **Never pure white.** The page is warm bone (`#f2f0eb`), which is easier on the eyes and looks less like a spreadsheet.
- **Separate signal colours for risk**: mint for in-target, amber for needs work, red for high risk. The brand colour is never used to mean "danger", so a page full of crimson branding never looks like a page full of warnings.
- **Glass**: translucent panels with drifting coloured orbs behind them, so the interface feels light rather than like a form.

### The accessibility rule that changed real decisions
Every piece of text must pass a contrast check against its background, and no reading text is smaller than 28px on a 1080px-wide design. This forced real changes: a number coloured amber on white failed the check, so the amber was darkened until it passed. **The design was adjusted to fit the rule, not the other way round.**

### What to remember
- A design system is **a short list of rules**, not a pile of components. Ours fits on one page.
- Colour must never be the only way something is communicated, because some people cannot distinguish them.

---

## PHASE 16 · Deployment

### What we built
The app, live on the internet, updating automatically whenever work is merged.

### How it works

| Part | Where | How it gets there |
|---|---|---|
| Frontend | **Vercel** | Connected to GitHub. Every merge to `main` builds and deploys. Every pull request also gets its own preview link. |
| Backend | **Render** (Singapore) | Connected to GitHub. Every merge rebuilds and restarts. The build command runs `alembic upgrade head`, so the database shape updates with the code. |
| Database and sign-in | **Supabase** | A hosted service; no deployment needed. |
| AI | **Groq** | An outside API, called over the internet. |

**Secrets live in the hosting dashboards, never in the code.** Database passwords, API keys and service keys are set as environment variables in Vercel and Render. They are never committed to Git. This is the single most common serious mistake in junior projects, and avoiding it is worth saying out loud.

**The free-tier trade-off.** Render's free plan puts the server to sleep after 15 minutes of no use, and the next request takes about 50 seconds to wake it. We know this and work with it: the tour needs no server at all (so a first-time visitor sees a full example instantly), and before anything public we wake the server first. The fix, when it is needed, is either a paid plan or a monitoring service that pings the health endpoint every few minutes.

### What to remember
- **Continuous deployment**: merge → live, automatically.
- **Preview deployments**: every pull request gets its own URL, so a change can be seen before it is merged.
- **Secrets in environment variables**, never in the repository.

---

## PHASE 17 · The tour (guest mode)

### The problem it solved
Before the Google sign-in app was published, only hand-listed test emails could sign in. Anyone else clicking "sign in" would hit an error. Posting a launch link in that state would have made a bad first impression on exactly the people we most wanted to impress.

### What we built
A full example account that anyone can explore with no sign-in: a sample athlete with six weeks of history, reports, a plan, progress, alerts and a coach's squad view.

### How it works, and why this way

The naive approach is to put fake data in the frontend. We did not do that, because fake data drifts away from what the real product produces, and then the demo is a lie.

Instead there is a **generator script** that runs the real application against a temporary database, creates the sample athlete and squad by calling the real endpoints, and writes the result to a single JSON file that ships with the website.

```
backend/scripts/make_tour.py  →  frontend/public/tour/tour.json  (~150 KB)
```

**Every number in the tour was produced by the real scoring engine.** When we rewrote all the coaching language, we re-ran the script, and the tour updated itself.

**Date shifting.** The file is generated once, but the reports should always look recent. When the tour loads, every date in it is shifted forward by the time elapsed since it was generated, so "six weeks of history" always ends today.

**Read-only by design.** The service layer wraps every function: in guest mode, reads come from the tour file and writes are refused with a clear message. The pattern:

```js
const tour = (fn, real) => (...args) => (isGuest() ? fn(...args) : real(...args));
export const myTeams = tour(async () => (await loadTour()).teams, () => get('/teams/mine'));
```

**A bug worth knowing.** The first version checked `isGuest()` once when the file loaded. But a visitor can start the tour *after* the page has loaded, so the check had already run and given the wrong answer. The fix is the wrapper above: the check now runs **at call time**, every time.

**The visitor can still try their own video.** Tracking and scoring need no account, so a tour visitor can analyse their own clip. The report is kept for that visit only, and the page says so plainly.

### What to remember
- **Generate demo data with the real engine.** A demo that drifts from the product is worse than no demo.
- **Call-time checks, not load-time checks**, for anything that can change while the page is open.

---

## PHASE 18 · The plain-English rewrite

### What happened
Everything worked, but the reports were hard to read. They were written in coaching language: "the loaded position", "no whip left to release", "brace the front leg", "butt wink". A coach understands those words. A 15-year-old training alone, often reading English as a second language, does not.

### What we did
Rewrote every player-facing word in the product: all 65 check names, their meanings, all 195 coaching lines (three per check), the 57 drills, the alerts, the plan notes, the setup hints and the page labels. We also instructed the AI to write the same way.

### Before and after

| Before | After |
|---|---|
| "Racket arm in the loaded position" | "Elbow before you swing" |
| "Your arm is too straight behind you, so there is no whip left to release. Bend the elbow more in the load." | "Your arm is too straight behind you before you swing, so the swing is slow. Bend your elbow more before you swing." |
| "Needs about 10° less — a little" | "Small change needed: 10° away from the target" |
| "the move lifters call 'butt wink'" | "Your lower back curves at the bottom of the squat. This is the most risky mistake in a squat." |

### Two things this taught

**1. The headline was contradicting itself.** The old line said "Needs about 10° less" right above a sentence saying "bend your elbow more". Both were correct — the angle number goes down as the elbow bends — but together they read as a contradiction. The new format states the size of the problem and leaves the direction to the sentence.

**2. A real bug was hiding in the words.** While rewriting the badminton knee-bend check, it turned out the "too low" and "too high" sentences were **the wrong way round**. A player who was not bending their knees enough was being told they were bending too much. It had been there since the check was written and no test could catch it, because both sentences were valid English in valid places. **Rewriting content found a logic bug that reading code had not.**

### What to remember
- **Write for the person who has nobody to ask.** If a word needs a coach to explain it, it has failed.
- Old reports keep their old words (because of the flat storage in Phase 7), so nobody's history was rewritten.

---

# PART 4 · THE CONCEPTS EXPLAINED

Plain explanations of every technical word in this guide. Read this part whenever something above was unclear.

### Frontend and backend
The **frontend** is everything that runs in the user's browser: the screens, the buttons, the tracking. The **backend** is the program running on a server that the frontend talks to over the internet.

### API
An **API** is the list of things one program will do for another, and how to ask. Ours is a **REST API**: each thing has a web address and a verb.

`GET /api/v1/me/plan` means "give me my weekly plan". `POST /api/v1/movements/badminton-smash/score` means "here are measurements, score them".

GET reads, POST creates, PUT updates, DELETE removes. SkillLens has about 52 endpoints.

### JSON
The format data travels in. It is text that looks like this:

```json
{ "total": 78.9, "grade": "Good", "injury_risk": "Medium" }
```

Both JavaScript and Python read and write it, which is why it is the standard between a frontend and a backend.

### Framework / library
A **library** is code you call. A **framework** is code that calls you: it provides the structure and you fill in the parts. React and FastAPI are frameworks; MediaPipe and axios are libraries.

### Component (React)
A reusable piece of a screen, written as a function that returns what to show. `MetricGauge` is a component: give it one check's result and it draws the bar, the target zone, the marker and the coaching line. It is used on every report without being rewritten.

### State
Information a screen remembers while it is open: which tab is selected, whether data has loaded, what the user typed. In React this is held with `useState`, and when state changes the screen redraws itself.

### Routing
Deciding which screen shows for which address. `/app/reports` shows the list, `/app/reports/<id>` shows one report. Handled by React Router.

### Build
Turning the source code into files a browser can load fast. Vite does this: it bundles, minifies and fingerprints the files. `npm run build` produces the folder that gets deployed.

### Database, SQL, Postgres
A **database** stores data in tables of rows and columns. **SQL** is the language for asking it questions. **PostgreSQL (Postgres)** is a specific, free, very reliable database. Supabase hosts one for us.

### ORM
**Object Relational Mapper.** Lets you work with database rows as normal objects in your language instead of writing SQL by hand. SQLAlchemy is ours. Safer (it prevents SQL injection) and easier to read.

### Migration
A versioned change to the database's shape, written as a file so it can be applied to any copy of the database in the right order. Alembic manages ours. Without migrations, changing a live database means risking everyone's data.

### Schema
The shape of the data: which tables exist, which columns they have, what type each one is.

### Authentication vs authorisation
**Authentication** is "who are you" (sign-in). **Authorisation** is "what are you allowed to do" (can this coach see this player's report). Both matter; they are different problems.

### JWT
**JSON Web Token.** A small signed piece of text proving who someone is. Anyone can read it; only the issuer can create a valid one. Our server verifies the signature using Supabase's public keys (**JWKS**) on every protected request.

### OAuth and PKCE
**OAuth** is the standard that lets you sign in with Google without giving us your password. **PKCE** is the part of it designed for apps that cannot keep a secret, like anything running in a browser.

### Environment variable
A setting given to a program from outside it, rather than written in the code. Used for anything secret or anything that differs between your computer and the live server: database URLs, API keys. Set in the Vercel and Render dashboards.

### Deterministic
Same input, same output, every time. Our scoring engine is deterministic. A language model is not.

### LLM
**Large Language Model.** The kind of AI that writes text, like Llama or GPT. Good at language; unreliable at facts unless you give it the facts.

### RAG
**Retrieval-Augmented Generation.** Fetch the relevant pages from your own trusted material first, then ask the model to answer from those alone. It is how you stop a model inventing things, and how every answer can show its source.

### Embeddings and vector search
Turning text into a list of numbers that captures its meaning, so that "my elbow collapses" can match "elbow bend" even with no shared words. We do *not* use this yet — our retrieval is word overlap — but it is the planned upgrade. Being able to say why you chose the simpler option is better than using the fancier one by default.

### Pose estimation
The computer-vision task of finding a human body's joints in an image. MediaPipe Pose does ours, returning 33 landmarks.

### Landmark
One tracked body point: x, y, and a visibility score.

### Git, branch, commit, pull request, merge
**Git** records every change. A **commit** is one saved change with a message. A **branch** is a separate line of work, so unfinished work never touches the live version. A **pull request** proposes merging a branch, and is where review happens. **Merging** brings it into `main`, which deploys.

### CI/CD
**Continuous Integration / Continuous Deployment.** Tests run automatically on every change, and merged work deploys automatically.

### Unit test
A small automated check that one piece of code behaves correctly. We have 127 on the backend. Their real value is that they catch a change that breaks something you had forgotten about.

### Monorepo
One repository holding several related projects (our frontend and backend).

---

# PART 5 · THE DECISIONS, AND WHY

Interviewers care far less about what you used than about **why you chose it and what you gave up**. Every one of these is a question you can be asked.

### 1. Rule-based scoring, not machine learning
**Chose:** a deterministic engine of target ranges and weights.
**Instead of:** training a model to score technique.
**Why:** the product's promise is that a score change means a technique change. A model gives different answers on the same input, cannot explain itself, and could not be checked by a coach. Rules can be reviewed line by line by a human expert.
**Gave up:** the ability to spot patterns nobody thought to encode.
**When I would change it:** once there is a large set of videos scored by real coaches, a model could be trained and compared against the rules — but the rules would stay as the explainable layer.

### 2. Tracking in the browser, not on the server
**Why:** privacy (we never receive the video), cost (no bandwidth or processing bills), speed (no upload wait).
**Gave up:** a slow phone is slower, and we cannot re-analyse an old video with an improved model because we do not have it.
**Trade accepted:** the privacy promise is worth more than re-analysis.

### 3. JavaScript, not TypeScript
**Why:** a solo-built product where speed of change mattered; the API's data shapes are validated on the server by Pydantic anyway.
**Gave up:** compile-time safety on the frontend.
**Honest answer in an interview:** "On a team, or past a certain size, I would use TypeScript. For this, the cost outweighed the benefit."

### 4. Flat storage of reports
**Why:** so improving a target range tomorrow never rewrites a player's history.
**Gave up:** some duplication — the same coaching sentence is stored on many rows.
**Worth it:** storage is cheap; trust is not. And it is what made the plain-English rewrite safe.

### 5. Word-overlap retrieval, not embeddings
**Why:** 65 passages is small. Word overlap is instant, needs no embedding service, costs nothing, and is easy to debug.
**Gave up:** matching questions that use different words for the same idea.
**The upgrade path:** vector search, once the written library is big enough to justify it.

### 6. Fixed measurement windows per repetition
**Why:** so the same movement scores the same regardless of what surrounds it in the clip.
**Gave up:** a little accuracy on unusually slow or fast repetitions.
**The principle:** when measuring change over time, consistency beats precision.

### 7. The typical rep, not the best rep
**Why:** a report built on your luckiest attempt is flattering and useless.
**Extra benefit:** the spread between reps becomes a coaching point in itself.

### 8. Free hosting tiers
**Why:** the mission is affordability; a product for people who cannot afford coaching should not need funding to exist.
**Gave up:** the server sleeps after 15 minutes and takes about 50 seconds to wake.
**Worked around:** the tour needs no server, so a first-time visitor is never left waiting.

### 9. Marking everything unverified
**Why:** the target ranges come from published coaching material, not from a coach we hired. Every report says so.
**Why it is a strength:** a health-adjacent product that overstates its authority is dangerous. Saying "treat this as a guide" is the correct engineering answer, and interviewers notice it.

---

# PART 6 · MISTAKES, AND WHAT THEY TAUGHT

Have two or three of these ready. A specific debugging story with a root cause is the most convincing thing you can tell an interviewer.

### 1. The same video scored differently every time
**Symptom:** analysing one clip twice gave two different scores.
**Cause:** MediaPipe's VIDEO mode carries tracking state between frames and between clips.
**Fix:** switch to IMAGE mode, where every frame is independent.
**Lesson:** when a product's promise is consistency, you must hunt down every source of hidden state.

### 2. Identical repetitions scored differently
**Symptom:** three identical squats in one clip got three different scores.
**Cause:** reps were measured over variable windows — the gap between peaks — so the window length depended on what came next.
**Fix:** fixed windows around each peak.
**Lesson:** make the measurement independent of its surroundings.

### 3. The protein-powder answer
**Symptom:** a question about protein powder was answered "from" a badminton passage.
**Cause:** one common filler word in common was enough to make the match count.
**Fix:** ignore any word appearing in more than 30% of passages.
**Lesson:** in retrieval, a weak match is worse than no match, because it produces a confident wrong answer.

### 4. The database password with an @ in it
**Symptom:** the backend could not connect to the database at all.
**Cause:** the password contained `@`, which is the character that separates the password from the host in a connection URL. The driver read half the password as the hostname.
**Fix:** a password without special characters (or percent-encode it).
**Lesson:** when something fails at the very first step, suspect the format of what you passed in before suspecting the service.

### 5. Praising a fault
**Symptom:** the "what you are doing well" section listed a check whose coaching line said the player was doing it wrong.
**Cause:** strengths were selected by severity. A check just outside its range still scores about 99, so its severity was "none" — but its guidance status was "needs fixing".
**Fix:** require both: severity none **and** guidance status good.
**Lesson:** two nearly-identical conditions in a codebase will eventually disagree. Be explicit about which one you mean.

### 6. The guest check that ran too early
**Symptom:** the tour worked if you loaded the page already in guest mode, and broke if you started the tour from the home page.
**Cause:** the check ran once when the file first loaded, before the visitor had clicked anything.
**Fix:** wrap the calls so the check runs at call time.
**Lesson:** anything that can change while the page is open must be read when it is used, not when the code loads.

### 7. The two coaching lines that were swapped
**Symptom:** found while rewriting the language — a player who was not bending their knees enough was told they were bending too much.
**Cause:** `cue_low` and `cue_high` were the wrong way round for one check.
**Why no test caught it:** both sentences were valid English in valid places. Only a human reading it as a player would notice.
**Lesson:** tests check that code runs correctly. They do not check that it says the right thing. Content needs review too.

### 8. Two test fixtures silently fighting
**Symptom:** privacy tests passed, but for the wrong reason.
**Cause:** two pytest fixtures each set the same dependency override; the second silently won.
**Fix:** a single holder object that both use.
**Lesson:** a passing test proves nothing until you have seen it fail for the right reason.

---

# PART 7 · INTERVIEW QUESTIONS AND ANSWERS

Answer in your own words. These are the shapes, not scripts.

### "Tell me about SkillLens."
> It is a free AI sports coach that works from a phone camera. You film one movement, and it tells you in plain English what your technique is doing wrong, how risky it is for injury, and which exercises fix it, then tracks whether you are improving. It covers 10 sports. I built it because good coaching costs more than most families in India can pay, so most young players never have anyone check their technique. It started as a hackathon prototype my team won, and I rebuilt it into a live product.

### "Walk me through what happens when a user uploads a video."
Use the nine steps in section 2.2. Say the numbers: 33 landmarks, 15 frames per second, 65 checks, only the measurements leave the device.

### "Why is the pose tracking in the browser?"
Privacy, cost, speed — and then the trade-off: slower on old phones, and we cannot re-analyse old videos because we do not keep them.

### "Why didn't you use machine learning for the scoring?"
Determinism, explainability, reviewability. Then say when you *would*: once you have a large set of coach-scored videos, you could train a model and compare it with the rules.

### "How do you stop one user seeing another's data?"
Every request carries a JWT, verified against Supabase's public keys. Every database query is filtered by that user's id. There is a test that tries to read another user's report and fails if it succeeds.

### "How do you keep the AI from making things up?"
RAG. The model only gets passages from our own library and is told to answer from those alone or say it does not know. Answers show their source. We also drop over-common words from matching, because a weak match produces a confident wrong answer — which we learned the hard way.

### "What was the hardest bug?"
Pick one from Part 6 and tell it in four beats: symptom → what I thought → the real cause → the fix and what it taught.

### "What would you do differently?"
> Three things. First, test with real recorded videos much earlier — I built the whole measurement model before I had clips to check it against, and that order was backwards. Second, write the player-facing language in plain words from the start, because rewriting it later found a logic bug that had been hiding in the wording. Third, I would use TypeScript if I were working on this with other people.

### "What is unfinished?"
> Three things, and I would say them before being asked. The target ranges are not yet signed off by a qualified coach, and every report says so. Accuracy has not been tested against a large set of real recorded clips. And the guardian confirmation emails need an email service configured.

### "How would you scale it?"
> The tracking already scales for free, because it runs on each user's device. The backend is stateless, so it scales horizontally behind a load balancer. The first real pressure point is the database on reads, which I would handle with indexes on `user_id` and `created_at` and a read replica. The AI calls are already cached by question plus library version. The first thing I would actually pay for is a non-sleeping server instance.

### "What are you most proud of?"
> That it says "I don't know" honestly. Every target range is marked unverified until a coach signs it off, the AI refuses to answer outside its library, and we skip checks we could not see rather than guessing. In anything touching someone's body, being trustworthy matters more than being impressive.

---

# PART 8 · THE NUMBERS TO REMEMBER

| Number | What it is |
|---|---|
| **10** | Sports covered |
| **65** | Individual technique checks |
| **6** | Measurement layers (angles, vertical, distance, balance, timing, power) |
| **57** | Drills in the library |
| **33** | Body landmarks MediaPipe returns per frame |
| **15** | Frames per second we sample |
| **20** | Maximum clip length, in seconds |
| **8** | Maximum repetitions scored from one clip |
| **100** | What each movement's weights add up to |
| **127** | Automated backend tests |
| **52** | API endpoints |
| **7** | Database migrations |
| **30** | Days before an account deletion becomes permanent |
| **30%** | The common-word ceiling in retrieval |

**The stack, in one line:**
React · Vite · Tailwind CSS · MediaPipe Pose · Recharts — Python · FastAPI · Pydantic · SQLAlchemy · Alembic · pytest — Supabase (Postgres + Auth) · Groq (Llama 3.3 70B) — Vercel · Render · Git/GitHub

**The one-sentence architecture:**
> The browser tracks the body and sends only measurements; a FastAPI server scores them with a deterministic rule engine and stores the result in Postgres; an LLM is used only for optional explanation, grounded in our own library.

---

## A closing note

The most valuable thing in this project is not any single piece of technology. It is that every decision has a reason you can say out loud, and that the product tells the truth about what it does not know.

Learn the reasons, not just the names. Anyone can list "React, FastAPI, Postgres". Being able to say *why the scoring is rules and not a model* is what shows you built it.

---

*SkillLens · skill-lens-nu.vercel.app · github.com/aarya-1424/SkillLens*
