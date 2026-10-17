# What metrics are needed?
So this is an app for the gym baddies (used gender-neutrally, of course). Gym baddies care about structure, hitting PRs, tracking aesthetic gains, and actually seeing data-driven progress.

**Here is the master plan for what StrongOpening needs to do and the data it needs to capture:**

***


## 💠 Body Metrics (Aesthetics & Composition)
_Data points for physical measurements and body tracking over time._

### Body Mass:
* Current Weight (kg)
* Goal Weight (kg)
* Weigh-in Date & Time Stamp

### Circumference Measurements (cm):
Arms / Biceps
Chest
Waist
Hips
Thighs
Calves

### Visual Data:
* Progress Photos (Time-stamped image files)

***



## 💠 Workout & Set Metrics
_Raw data captured during active exercise logging._

### Workout Session:
* Workout Title / Name
* Start Time & End Time (Total Session Duration)
* Overall Session Notes

### Exercise Profile:
* Exercise Name
* Exercise Category (Weight/Reps, Bodyweight, Assisted, Timed, Cardio)
* Primary Muscle Group (e.g., Chest, Quads)
* Secondary Muscle Groups (e.g., Triceps, Glutes)

### Set Entry Data:
* Set Number / Order
* Set Tag (Warm-up, Working, Failure, Drop set)
* Weight / Load (kg)
* Reps
* Assistance Weight (kg - for assisted bodyweight)
* Duration (Seconds - for timed/cardio)
* Distance (km - for cardio)
* Perceived Effort (RPE 1–10 or RIR)
* Rest Time Taken (Seconds)
* Set Notes (Text notes for cues or equipment)

***


## 💠 Derived Analytics Metrics
_Calculated automatically from raw set logs rather than manually entered._
### Total Session Volume:
* $\sum (\text{weight} \times \text{reps})$ (excluding warm-up sets)
### Estimated 1RM (One Rep Max): 
* Calculated via Epley Formula: $\text{Weight} \times (1 + \frac{\text{Reps}}{30})$

### Personal Records (PRs):
* Max Weight Lifted
* Max Estimated 1RM
* Max Reps at Weight
* Max Duration

### Volume Distribution:
* Total working set count per muscle group per week
### Consistency: 
* Weekly/Monthly completed workout count and active streak count

***


## 💠 Recovery & Readiness Metrics
_Data used to gauge physical state and recovery status._

### Muscle Recency:
* Hours / Days passed since a specific muscle group was last trained

### (Maybe) Pre-Workout Check-in:
* Sleep Quality rating (1–5)
* Soreness level (1–5)
* Energy / Readiness score (1–5)

---
