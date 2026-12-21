# Micro-skills I use when writing

- **Turn a preference into a requirement.** When I say something should be easy, ask me to walk through it. Write down the action I expect and what I should see afterward.
- **Find the missing rule.** Take a story that sounds finished and change one detail. What if a different person tries it, or the same person tries twice? Use my answer to tighten the acceptance criteria.
- **Capture a trade-off.** When two options both make sense, write down what each would mean for the user. Record my choice, the reason, and what would make me revisit it.
- **Confirm the target before polishing.** For a visual request, identify the exact screen, element, state, and theme from the user’s example. Check the result in that state before calling the change complete.
- **Trace theme scope.** When changing appearance, verify the light and dark states across the affected screens, overlays, inputs, hover/focus states, and navigation. Keep theme preferences explicit and persistent; do not let entering a screen silently change them.
- **Fix the source of a visual mismatch.** Inspect the rendered structure and CSS cascade before adding overrides. Prefer one scoped rule for the component and its state over repeated global rules that conflict later.
- **Check the whole interaction.** Follow the main path and one important failure or reversal after a UI change. Make sure the control remains usable, the saved state persists, and the visible result matches the stored data.
- **Close the delivery loop.** After editing, review the diff and run the relevant checks. Only report a commit or push after verifying the command result and remote branch state.
