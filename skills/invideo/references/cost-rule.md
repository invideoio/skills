# Cost

Changes in the studios are free. Credits go to generating media (and scripts that generate), AI processing of media (transcripts, descriptions) and stock. Price it, say it, cap it.

- **Price first.** Run the generation as a dry run. It checks the inputs and gives the price without spending anything.
- **Say it.** Tell the person the price before you spend it. When the price is an estimate, say so.
- **Cap it.** Every paid call takes a credit cap; set it to the price you said. Nothing starts above the cap.
- **Once only.** Give every generation an idempotency key. A long job answers with a URL: follow it with status, never start a duplicate, and retry only with the same key, so a retry finds the first run instead of paying twice.
- **Report it.** On delivery, say what you spent.
