# 1. Create a new repo on github.com (via the web UI) — name it e.g. voice-agent-qa-pipeline
#    Make it Public. Don't initialize with a README (you already have one).

# 2. In your local folder with workflow.json and README.md:
git init
git add README.md workflow.json
git commit -m "Voice agent QA pipeline: confidence-gated classification, coaching, compliance auto-fail"
git branch -M main
git remote add origin https://github.com/<your-username>/voice-agent-qa-pipeline.git
git push -u origin main
