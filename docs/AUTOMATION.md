# Automation and self-recovery

## The stages
Each automatic run walks through: idea, source texts, research, script, fact-check, automatic repair, storyboard, on-screen visuals, pictures and clips, narration, render, optional footage cut, Shorts, SEO and thumbnail, package, and finally **Review**. Optional stages (pictures, footage, Shorts, SEO) fail soft: they add a note and the run still reaches review. Finished stages are kept if you stop, and you can resume.

A run is built to keep going but it **never approves or publishes** anything.

## The scheduler
On **Automation Schedule** you choose, per channel:
- **How often**: every day, weekdays, once a week or chosen days
- **Time** and **videos each time**
- **Daily cap**: the most automatic runs per channel per day. The default is 3 and you can change it. It is the app's own safety limit (it protects the PC and your review time), not a model limit. A run that fails before a script exists does not count toward it.
- The saved video settings (length, voice, picture maker, repair policy, music and more)

Rules:
- It works **while the app is open**. If the PC was off at the chosen time, the plan starts as soon as the app runs again the same day.
- Only **one run works at a time on the whole PC** (the model and FFmpeg use the whole machine).
- Your **approved ideas** are used first.
- A plan is marked as started *before* it runs, so a crash cannot make it start again and again.
- Sounds and window-title marks tell you when a video is ready or something needs you; **Notifications** lists what happened while you were away.

## Self-recovery
After a run stops, the app decides whether to carry on by itself. It never invents facts and never retries forever: at most **3 automatic attempts**, and nothing is repeated that cannot change.

| What happened | What the app does |
|---|---|
| The app was closed during a run | The run is marked *Interrupted*. Resume it, or let the scheduler resume unfinished runs from the last two days at start-up (up to two per channel) |
| A temporary problem (timeout, connection, busy model, rate limit, server error) | Waits and resumes: about 10, 20, then 30 seconds |
| The chosen idea has no usable sources (idea picked by the app, before a script exists) | Tries simpler searches, then the next best idea |
| The idea had no usable sources and you typed the topic | No automatic retry: use a plainer topic or add your own sources |
| A step reports nothing for 25 minutes | The stuck step is stopped and the run resumes |
| The model is too slow or runs out of memory | Falls back to a smaller installed model and says so |
| The voice fails | Another voice is used |
| The render fails | Simpler render settings are used |
| The model is not installed | Stops at once (preflight) with instructions |
| The channel is paused, the daily cap is reached, no voice is chosen, or you cancelled | Not retried |

Work done so far is never thrown away for a new idea: a different idea is tried only before a script exists.

## Reviewing a run
Every sentence of the script is marked as backed by a source, not backed, or other. You can approve the script, or redo the voice and video, the storyboard, or everything. Choose what happens to unsupported sentences on the Automation page: by default only those with specific facts (numbers, dates, names) are removed and the rest are flagged.
