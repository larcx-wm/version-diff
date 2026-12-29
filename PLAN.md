# Version diff

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Compare the old and new versions of a world model on the same scenes, show what got worse, and hold or roll back the release.

## Has anyone done it?
Nearly. No one was found selling old-versus-new checks for world models: TetraState shows a way to compare results test by test but only tried it on changed test code, while Antioch and Voxel51 sell similar comparison for robot systems and ordinary vision models.

## What is still missing
A demonstration on two trained versions of the same world model, a way to find newly broken situations outside a fixed test set, and a link from each change to the training clips behind it. I found no team saying it would buy this separately. Private release checks at Wayve, Waymo or NVIDIA would not show up in public pages, and I did not find any description of them.

## The simplest thing people would do instead
A script that runs both versions on a fixed test set after each training run, breaks scores down by type of situation, and keeps side-by-side videos in an ordinary experiment tracker.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
