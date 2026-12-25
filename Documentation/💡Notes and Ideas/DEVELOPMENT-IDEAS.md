# Development ideas: TEST.VIDEO.DiamondGamut

Ideas that are visible in the code. This is not a plan. Roadmap items live only in the root `roadmap.htm` of the APK.audio monorepo; this code cites none.

## The split from the SPOG meter bench

The README says the app is "decoupled from the monolithic SPOG test bench (`meter-input`)". The idea: one instrument, one repository, one tile, usable inside SPOG or alone. The reference implementation stays in `PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/`.

## What the name asks for

A diamond display needs video frames, R, G and B values, the two G-B and G-R plots and a limit test. None of these is in the code.

## A shared scaffold

The same drawing script serves several names. The direction it shows: give each tile a working shell first, then replace the simulated branch with the real input and the real arithmetic, repository by repository. The Goniometer, dBFS meter and analog VU siblings have already made that step for audio.

## A declared topic

`display.json` reserves `APK.audio/Test/DiamondGamut`. It points to a bus output that the code does not have yet.
