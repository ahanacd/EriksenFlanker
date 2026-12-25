Attentional Control & Conflict Processing in an Online Eriksen Flanker Task

Author: Ahana Chanda (BA English Hons. & Statistics Minor, Visva-Bharati University)
Platform & Stack: PsyToolkit (Experiment Design) • Python (pandas, scipy, statsmodels, matplotlib, seaborn)
Status: Completed Empirical Pilot Study (December 2026)

1. Project Overview

This repository contains the reproducible Python analysis pipeline, pre-specified Statistical Analysis Plan, anonymized datasets, and publication-grade figures for an independent empirical study investigating visual selective attention, response conflict, and cognitive control using the Eriksen Flanker Paradigm.
Participants identified the direction of a central target arrow (→ or ←) flanked by either congruent distractors (→→→→→, ←←←←←) or incongruent distractors (→→←→→, ←←→←←) across 100 main experimental trials.

2. Research Hypotheses

• H₁ (Flanker Congruency Effect): Incongruent trials will elicit significantly slower reaction times (RT) and higher error rates than congruent trials.
• H₂ (Post-Error Slowing): Correct responses immediately following an error trial will exhibit compensatory slowing compared to post-correct trials.
• H₃ (Speed–Accuracy Relationship): Individual differences in overall response speed will correlate positively with incongruent trial accuracy.

3. Recruitment Funnel & Data Cleaning

All data processing followed our pre-specified Statistical Analysis Plan (finalized prior to data inspection):

Processing Stage	Count	Retention / Exclusion Criteria
1. Total Study Link Accesses
	105	88 mobile/tablet, 15 laptop/desktop, 2 exited on consent
2. Initiated Desktop Flanker Task
	11	100 main experimental trials logged per session
3. Active Responders (> 0% Acc)
	10	Excluded 1 session with 0% valid keystrokes
4. Final Clean Sample (≥ 80% Acc)
	9	Excluded 1 low-accuracy session (69% accuracy); 900 trials retained

3. Recruitment Funnel & Data CleaningExport to Sheets
• Trial-Level Trimming: Incorrect trials were separated for error-rate calculation and post-error tagging; correct responses outside 150 ms – 1500 ms were trimmed prior to RT modeling.

4. Statistical Pipeline & Key Findings

• Distributional Diagnostics & H₁: Paired-samples t-tests, non-parametric Wilcoxon signed-rank robustness checks, Cohen's \(d_{z}\), and 10,000-iteration bootstrapped 95% confidence intervals confirmed a robust within-subject congruency slowdown across all 9 clean participants.
• Trial-Level Linear Mixed-Effects Models (LMM): Random-intercept models (RT ~ Condition + Trial_Index + (1 | Participant)) estimated across both raw RT (ms) and log-transformed RT (\(\log(\text{RT})\)).
• Secondary Cognitive Control Metrics (H₂ & H₃): Evaluated post-error slowing (+147.19 ms, Wilcoxon p = .0195) and inter-individual speed–accuracy trade-offs (r = 0.25, p = .51).

5. Repository Structure

Attentional Control & Conflict Processing in an Online Eriksen Flanker Task

Author: Ahana Chanda (BA English Hons. & Statistics Minor, Visva-Bharati University)
Platform & Stack: PsyToolkit (Experiment Design) • Python (pandas, scipy, statsmodels, matplotlib, seaborn)
Status: Completed Empirical Pilot Study (December 2026)

1. Project Overview

This repository contains the reproducible Python analysis pipeline, pre-specified Statistical Analysis Plan, anonymized datasets, and publication-grade figures for an independent empirical study investigating visual selective attention, response conflict, and cognitive control using the Eriksen Flanker Paradigm.
Participants identified the direction of a central target arrow (→ or ←) flanked by either congruent distractors (→→→→→, ←←←←←) or incongruent distractors (→→←→→, ←←→←←) across 100 main experimental trials.

2. Research Hypotheses

• H₁ (Flanker Congruency Effect): Incongruent trials will elicit significantly slower reaction times (RT) and higher error rates than congruent trials.
• H₂ (Post-Error Slowing): Correct responses immediately following an error trial will exhibit compensatory slowing compared to post-correct trials.
• H₃ (Speed–Accuracy Relationship): Individual differences in overall response speed will correlate positively with incongruent trial accuracy.

3. Recruitment Funnel & Data Cleaning

All data processing followed our pre-specified Statistical Analysis Plan (finalized prior to data inspection):

Processing Stage	Count	Retention / Exclusion Criteria
1. Total Study Link Accesses
	105	88 mobile/tablet, 15 laptop/desktop, 2 exited on consent
2. Initiated Desktop Flanker Task
	11	100 main experimental trials logged per session
3. Active Responders (> 0% Acc)
	10	Excluded 1 session with 0% valid keystrokes
4. Final Clean Sample (≥ 80% Acc)
	9	Excluded 1 low-accuracy session (69% accuracy); 900 trials retained

3. Recruitment Funnel & Data CleaningExport to Sheets
• Trial-Level Trimming: Incorrect trials were separated for error-rate calculation and post-error tagging; correct responses outside 150 ms – 1500 ms were trimmed prior to RT modeling.

4. Statistical Pipeline & Key Findings

• Distributional Diagnostics & H₁: Paired-samples t-tests, non-parametric Wilcoxon signed-rank robustness checks, Cohen's \(d_{z}\), and 10,000-iteration bootstrapped 95% confidence intervals confirmed a robust within-subject congruency slowdown across all 9 clean participants.
• Trial-Level Linear Mixed-Effects Models (LMM): Random-intercept models (RT ~ Condition + Trial_Index + (1 | Participant)) estimated across both raw RT (ms) and log-transformed RT (\(\log(\text{RT})\)).
• Secondary Cognitive Control Metrics (H₂ & H₃): Evaluated post-error slowing (+147.19 ms, Wilcoxon p = .0195) and inter-individual speed–accuracy trade-offs (r = 0.25, p = .51).

5. Repository Structure

Show Code
Download diagram SVG

6. How to Reproduce

1. Open notebooks/Eriksen_Flanker_Analysis.ipynb in Google Colab or Jupyter Notebook.
2. Install required Python libraries if running locally:bash
pip install numpy pandas scipy statsmodels matplotlib seaborn
Use code with caution.
3. Run all cells sequentially to reproduce the statistical outputs and 300-DPI figures from data/.

6. How to Reproduce

1. Open notebooks/Eriksen_Flanker_Analysis.ipynb in Google Colab or Jupyter Notebook.
2. Install required Python libraries if running locally:bash
pip install numpy pandas scipy statsmodels matplotlib seaborn
Use code with caution.
3. Run all cells sequentially to reproduce the statistical outputs and 300-DPI figures from data/.
