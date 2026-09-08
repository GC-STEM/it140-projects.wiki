# Testing and Debugging

Testing changes as your text-based game develops from design to prototype to final implementation. The project repository also provides automated GitHub checks, but those checks do not replace your own requirement-based testing.

## What Testing Means in This Project

Testing asks whether your work behaves as the assignment requires.

The emphasis changes by checkpoint:

- **Module Five — Design:** review whether the map, room/item relationships, flowcharts, and pseudocode describe a complete and consistent game design.
- **Module Six — Prototype:** run and test the movement prototype required by the milestone.
- **Module Seven — Final game:** run repeated playthroughs and test the complete game behavior against the Project Two requirements.

Always use the current D2L Brightspace **Guidelines and Rubric** as the authoritative requirements source.

## Test One Requirement at a Time

When a problem appears:

1. Identify the requirement or behavior you are testing.
2. Reproduce the problem with a small, specific example.
3. Read the error message or compare the actual result with the expected result.
4. Correct one problem at a time.
5. Run the same test again.
6. Retest related behavior after the correction.

This is usually easier than changing several parts of the project at once.

## Final Game Testing

For Project Two, do more than confirm that the program starts.

Your manual testing should cover the behaviors required by the current assignment, such as:

- Moving through rooms as designed
- Collecting items as required
- Handling the villain or ending condition correctly
- Displaying the required game information
- Preventing or handling invalid commands as required by the assignment
- Reaching expected win or loss outcomes

Test more than one route through the game when the design allows different paths.

## GitHub Project Checkpoint Check

Each push to your personal repository runs **IT 140 Checks**. The student-facing **Project checkpoint check** examines basic repository and checkpoint conditions appropriate to the current stage of the project.

The check understands the progression:

- Project One design work in Module Five
- The milestone prototype in Module Six
- The final source in Module Seven

A green result is useful evidence that the automated checks it performs passed. It is **not** proof that:

- Your map is winnable
- Your design satisfies every rubric criterion
- Every path through your game is correct
- Your final game meets every requirement
- Your assignment was submitted

Manual requirement-based testing is still required.

To review automated feedback, open your personal repository and go to **Actions → IT 140 Checks → Project checkpoint check**.

## If an Automated Check Fails

Read the check summary before changing anything.

Ask:

- Does the message identify a student-editable file I need to correct?
- Does it say a required project file is missing or still in its starter state?
- Does it identify a syntax or basic structure problem?
- Or does the failure appear to come from a course-managed workflow or support file?

Correct your own project file when the feedback identifies a student-work problem. If the failure appears to be a repository or workflow problem, report it through the course repository's **Issues** area rather than editing course-managed files.

## Do Not Change Course-Managed Tests or Checks to Make Them Pass

If a provided test or automated check reports a problem with your student work, correct the student-editable project file rather than changing the course-managed test, workflow, or configuration.

If you believe the check itself is wrong, report the technical problem with enough detail for the course team to reproduce it.
