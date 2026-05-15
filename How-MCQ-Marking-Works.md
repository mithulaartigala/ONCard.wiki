### How MCQ Marking Works

MCQ marking in ONCard is **deterministic**, not LLM-graded. Once the choices exist, ONCard does not ask the model to decide whether your pick was right. It compares your selected option against the saved correct index and then applies a scoring formula.

**You may refer to:**
- [How MCQ choices are built](#how-mcq-choices-are-built)
- [What counts as the correct answer](#what-counts-as-the-correct-answer)
- [How marking is decided](#how-marking-is-decided)
- [What affects the score](#what-affects-the-score)
- [Why hints and timing matter](#why-hints-and-timing-matter)
- [What gets saved after marking](#what-gets-saved-after-marking)

### How MCQ choices are built

An MCQ card always starts from 4 normalized answers.

- `answers[0]` is the correct answer
- `answers[1]`, `answers[2]`, and `answers[3]` are wrong answers

Before ONCard accepts an MCQ set, it validates that:
- there are exactly 4 answers
- answers are not blank
- answers are unique
- answers are not throwaway choices like "All of the above"
- answers are not obviously fake or easy distractors
- answers have roughly similar length and specificity

After that, ONCard shuffles the visible choices and stores:
- `choices`
- `correct_index`
- `correct_answer`

Changing the card question changes the MCQ cache key, so stale answer sets do not silently carry across a rewritten question.

### What counts as the correct answer

The correct answer is not discovered at marking time. It is already known when the MCQ payload is built.

- The first normalized answer is treated as correct.
- ONCard shuffles the visible order.
- The app remembers where the correct answer landed after shuffling.

So marking is simply checking whether the selected index matches `correct_index`.

### How marking is decided

If your selected choice matches the stored `correct_index`, the result state is `correct`.

If it does not match, the result state is `wrong`.

From there, ONCard computes:
- `marks_out_of_10`
- `how_good`
- short review text
- timing and hint metadata

There are currently two MCQ surfaces:
- the native **MCQ tab**
- the **web lesson** flow

Both use the same scoring idea:
- correctness matters most
- faster correct answers score better
- more hints reduce the score
- harder cards get a small bonus

The timing curve is implemented slightly differently between those two surfaces, but the scoring model is the same.

### What affects the score

MCQ marks are based on four main factors:

### 1. Correctness

This is the main split.

- Correct answers score from a strong base.
- Wrong answers still receive a low formula-based score instead of an automatic hard zero.

That means ONCard currently measures MCQs more like "quality of performance" than simple right-or-wrong exam marking.

### 2. Response speed

ONCard estimates a target answer time using:
- question length
- card difficulty
- hints used

Then it computes a `speed_factor`.

Faster answers keep more of the available score.
Slower answers reduce the score.

### 3. Hints used

Hints reduce the score through a multiplier.

More hints used:
- increase the target time a bit
- reduce the final score multiplier
- reduce the hidden `how_good` value

### 4. Card difficulty

Harder cards receive a small positive bonus.

This bonus is not huge, but it helps separate an easy correct answer from a harder correct answer.

### Why hints and timing matter

ONCard is trying to measure more than correctness. It also wants to estimate confidence and fluency.

That is why the saved MCQ report includes values like:
- `response_time_seconds`
- `target_seconds`
- `speed_factor`
- `hint_multiplier`
- `difficulty_bonus`

These values feed both user-facing results and internal analytics.

### What gets saved after marking

When an MCQ is marked, ONCard saves an attempt record with fields such as:
- `marks_out_of_10`
- `how_good`
- `state`
- `selected_answer`
- `correct_answer`
- `response_time_seconds`
- `hints_used`
- `mcq: true`

In the web lesson flow, ONCard also stores the attempt source as `web_lesson`.

### Important distinction from normal grading

Normal written-answer grading in the Cards tab uses the AI grader and can evaluate meaning, partial correctness, and explanation quality.

MCQ marking is different.

Once the choices exist, MCQ marking is rule-based:
- compare selected choice to correct choice
- apply the score formula
- save the result

That makes MCQ sessions fast, cheap, and consistent.
