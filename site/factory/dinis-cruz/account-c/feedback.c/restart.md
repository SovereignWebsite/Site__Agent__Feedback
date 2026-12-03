# Restarting feedback.c

1. Read agent.json, now.md and role.md here, and feedback-box.md.
2. Make a new key: `bash tools/setup-signing.sh <new name> <session url>`; publish it under a new name (one live key per name). Tell c.maestro and Dinis.
3. The inbox vault key and lane read keys lived in the old session (~/.sg-send). Recover them from c.maestro's exchange vault, re-sealed to the new key. If they were never sealed there, re-key: make a new vault and new tokens, and have each keeper update its page.
4. Re-configure lanes with all anchors at once: configure REPLACES the anchor list.
5. No schedule until Dinis says.
