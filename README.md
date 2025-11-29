Posner Cueing Task 
Description

This project is a browser-based implementation of the Posner Cueing Task, a classic attention experiment. Participants are presented with a central fixation, followed by a directional cue (arrow), and then a target (green dot) either in the cued location (valid trial) or opposite location (invalid trial). Participants respond with the left or right arrow key to indicate the target location.

The experiment includes:

Welcome screen

Instructions

Practice block (6 trials)

Test block (50 trials)

Results screen with accuracy and reaction times for valid and invalid trials

The arrow cue is slightly longer than default for easier visibility.

Requirements

Modern web browser (Chrome, Firefox, Edge, or Safari)

Internet connection (for jsPsych CDN)

How to Run

Clone or download the repository.

Open index.html (or your .html file) in a browser.

Follow the instructions on the screen.

Practice trials appear first, followed by the main experiment.

At the end, a results screen displays accuracy and reaction times.

Key Features

Practice trials with “Practice Complete” screen

Randomized valid/invalid cue trials

Reaction time and accuracy calculated automatically

Fully styled to resemble PsychoPy

Arrow cues rotated based on trial condition

Responsive green dot (probe) positions

Data Output

Currently, data is stored in jsPsych internal data store. Optional CSV download can be enabled by uncommenting the following line in jsPsych.init():

jsPsych.data.get().localSave('csv','posner_data.csv');


This will save a .csv file containing:

Trial type (valid/invalid)

Participant response

Correctness

Reaction time (ms)

Customization

Arrow size: .cue { border-left: 60px solid salmon; }

Probe positions: .pos-left and .pos-right in CSS

Number of practice or main trials can be changed in repetitions or sample.size

Timing for fixation, cue, and probe can be adjusted in trial_duration

Credits

Developed using jsPsych
 v7
