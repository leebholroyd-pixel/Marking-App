# Marking Desk

A single page app for drafting higher education marking feedback.

1. Upload the assessment brief and rubric. Learning outcomes, band descriptors and context are extracted and can be edited.
2. Upload a student's files (PDF, Word, PowerPoint, Excel, code, notebooks, zips, images) and choose summative or formative feedback.
3. Edit the draft and copy it into SpeedGrader. The lecturer sets the final grade.

The web version needs an Anthropic API key, entered under Settings. The key is stored only in your browser and sent only to api.anthropic.com. Student files are read in the browser and sent only to the Claude API to generate the draft. Nothing is stored on a server.
