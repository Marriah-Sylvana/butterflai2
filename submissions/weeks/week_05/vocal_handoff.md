HANDOFF
turns: not reliably reconstructible from this exported conversation segment; Week 05 session completed through Task 55
learns by: example-in-context, incremental executable code, and comparison with observed results (working preference inferred from session; not an explicit student declaration)
domain: point processes | level: 3 (provisional; inherited course prior, not independently reassessed) | milestone: 3 not independently verified | anchor: time-rescaling statistic
other deployed: none independently evidenced by a student explanation in the available wrap-up exchange
other open: point-process intensity, fixed two-dimensional likelihood, quadrature mesh, held-out scoring, marginal intensity, time-rescaling statistic
domain: statistical inference | level: 3 (provisional; inherited course prior, not independently reassessed) | milestone: 3 not independently verified | anchor: paired difference versus seed variability
other deployed: none independently evidenced by a student explanation in the available wrap-up exchange
other open: held-out likelihood, paired comparison, standard error, initialization spread, validation-only stopping, data leakage, reproducible cache identity
domain: solar cycle physics | level: 2 (provisional; inherited course prior, not independently reassessed) | milestone: 2 not independently verified | anchor: Waldmeier effect
Waldmeier effect | claim: no | prior: none | end: introduced | "no quote"
other deployed: none independently evidenced by a student explanation in the available wrap-up exchange
other open: ridge, envelope peak, nominal 15-degree crossing, latent belt centre, emergence timing
domain: machine learning | level: 2 (provisional; first ML week; not independently reassessed) | milestone: 2 not independently verified | anchor: conditioning
neural field | claim: no | prior: none | end: introduced | "no quote"
multilayer perceptron | claim: no | prior: none | end: introduced | "no quote"
activation function | claim: no | prior: none | end: introduced | "no quote"
tensor | claim: no | prior: none | end: introduced | "no quote"
automatic differentiation | claim: no | prior: none | end: introduced | "no quote"
gradient descent | claim: no | prior: none | end: introduced | "no quote"
Adam optimizer | claim: no | prior: none | end: introduced | "no quote"
learning rate | claim: no | prior: none | end: introduced | "no quote"
epoch | claim: no | prior: none | end: introduced | "no quote"
initialization | claim: no | prior: none | end: introduced | "no quote"
conditioning | claim: no | prior: none | end: introduced | "no quote"
FiLM | claim: no | prior: none | end: introduced | "no quote"
validation set | claim: no | prior: none | end: introduced | "no quote"
other deployed: none independently evidenced by a student explanation in the available wrap-up exchange
other open: warm start, PyTorch Lightning, checkpoint, seed, epoch budget, architecture, generalization, simulation calibration

WEEK 05 SCIENTIFIC AND IMPLEMENTATION HANDOFF — grounded in the user's measured CPU taste-profile outputs

Profile and protocol:
- Notebook: 05_neural_fields.ipynb; user worked in Copy_of_05_neural_fields.ipynb. Tasks 44–55 were implemented and Figures 2–10 produced, including the final Figures 8–10.
- CPU `taste` profile. Development evidence is limited to scored folds 18N and 19N (one northern wing per fold); not the complete nine-cycle LOCO profile. Cycles 16, 20, 22 remained sealed.
- Same 2D point-process likelihood and emission: Lambda = c softplus(B - 1), Bcrit=1, alpha=1, one global c. Fixed |latitude| in 0..60 degrees, s=-6..+11 years from each hemispheric cycle's fitted 15-degree crossing, frozen quadrature mesh; per-fold training-derived shared clock mu_b. The held-out wing's own events determine its alignment only. Own area-record amplitude and hemisphere permitted conditioning. Epochs selected by separate validation, held-out wings never used for stopping.
- The experiment is a single-knob replacement of a parametric latent belt with a neural latent field; conditional variants compare how the same permitted wing metadata enters a network. Scores in nats per hemicycle-year are comparable only under the same fixed observation protocol.

Four predictions and how measurements adjudicated them:
1. Prediction: a neural likelihood fit would improve in-sample NLL. Outcome: not supported for the measured unconditional fit: neural in-sample NLL -30.2848 vs Week 3 baseline -33.0922 and Week 4 champion -41.3760 (lower is better). The predicted gain did not occur in that comparison.
2. Prediction: held-out NLL would improve. Outcome: mixed, not a universal win. FiLM -49.6839 and concatenation -45.2018 beat the Week 3 baseline -41.7676 in average held-out NLL on 18N+19N; unconditional -27.5044 did not. None beat the Week 4 champion -65.9991.
3. Prediction: FiLM would beat concatenation. Outcome: correct as an ordering on the two scored wings, FiLM -49.6839 vs concatenation -45.2018, but the 4.4821 nats/yr gap is LESS than the measured seed spread 10.3396, so it is a tie by the notebook's prescribed rule. Do not claim a decisive FiLM victory.
4. Prediction: looking at the scored wing for stopping would buy approximately 0.1 nats/yr. Outcome: wrong in magnitude. The Section 3 notebook later reported stopping-leak advantage +4.7708 nats/hemicycle-year; this was much larger than 0.1. The held-out-optimal stopping rule is a leakage bound, NOT a legitimate predictive score. (An earlier diagnostic quoted a different value; use the latest original notebook's Section 3 printed result +4.7708.)

Core evidence:
- Task 44 NumPy/Torch double-precision likelihood agreement 1.137e-13; float32 difference approximately 7.938e-06 nats/hemicycle-year.
- Validation-selected LR=.003. Epoch budgets from current saved run: uncond=15, concat=15, FiLM=5. Note an earlier in-session budget of uncond=20; preserve the actual budget 15 embedded in the completed results and investigate/record why it changed before a full-profile rerun.
- Two-fold seed-42 leaderboard mean held-out NLL/hemicycle-year: Week 4 champion -65.9991 (15 params), neural FiLM -49.6839 (898 params), neural concat -45.2018 (642 params), Week 3 baseline -41.7676 (10 params), neural uncond -27.5044 (610 params). Paired neural-minus-champion: FiLM +16.3152 +/-8.2563; concat +20.7973; uncond +38.4948. Positive means WORSE than the champion. All neural models have 0/2 wins against champion.
- Three seed trials (42,43,44), held-out fold18N: uncond scores -47.610790,-49.510186,-48.488934 (SD .950596); concat -38.564120,-25.683583,-46.134288 (SD 10.339625); FiLM -46.709033,-50.168029,-44.439223 (SD 2.884901). The ORIGINAL professor-specified chosen seed spread is concatenation SD=10.3396, not FiLM or an average across models.
- Six two-fold checkpoints reconstructed, predicted counts identical to saved values to six decimals. JSON caches were found and reused for original professor's model/seed evaluation without retraining. Cache lives in Colab runtime filesystem unless explicitly copied to permanent storage.
- Task 54, fold18N: observed count 1138, champion expectation 1057.539 (simulation 1088), neural FiLM expectation 1564.925 (simulation 1626); observed latitude centroid 15.182 deg, champion 15.365, FiLM 15.563; observed latitude spread 6.695 deg, champion 7.185, FiLM 7.745. Visually recognizable butterfly structure does not establish better held-out likelihood; FiLM overpredicts count ~37.5%.
- Task 55 Figure10, exploratory development-wing latent fields: envelope peak versus log amplitude slopes: Week3 belt +0.000 years/unit, champion -1.706, neural concatenation -1.041. This is consistent with amplitude-dependent earlier peak timing (Waldmeier effect in emergence timing), but does not prove an independent solar law. Champion fitted shift c1=-2.636 years/log amplitude, distinct from measured envelope slope. Latent ridge at s=0: Week3 14.5 deg, champion 12.8, neural concat 16.2, nominal crossing gauge 15.0. The physical centre remains unresolved. Neural ridge reaches latitude boundary near s~6; the late-time behavior may be an artifact.

Important distinction from the notebook's prewritten conclusion:
- The original notebook Section 7 describes a near-tie on a larger GPU profile, and different numerical timing slopes. Those are not this student's measured CPU taste-profile results. This session's actual champion-vs-best-neural deficit is +16.3152 nats/yr and above the seed-spread rule. Treat every current ranking as provisional because only two scored wings were used.

Reproducibility and deferred work:
- Save or upload the completed live Colab notebook WITH outputs; the previously uploaded copy predates final Tasks 52–55.
- Copy JSON and .pt files from NEURAL_CACHE to persistent storage or the Week05 submission folder before any Colab reset. Verify paths and include them if the course allows large checkpoints; do not assume notebook outputs preserve the network weights.
- The Week 05 final deliverable includes this vocal_handoff.md, the completed notebook, and its generated figures/results. Submit/push them together.
- Future experiment: run all nine development LOCO folds on a full profile using unchanged protocol, validation-frozen training budgets and seeds; prediction to test: champion still has lower mean held-out NLL than neural FiLM (neural-minus-champion >0), or state an alternative directional prediction before running. This resolves whether the taste-profile gap survives more wings. No sealed cycles until the protocol is frozen.
- Defer longitude, stochastic (Cox) latent fields, and forecasting when a cycle starts. Do not work around these exclusions. Fourier features were intentionally deferred.
- Next week, paste the latest HANDOFF after the session prompt, so the tutor inherits both the experimental state and the unresolved distinctions.

Tutor closure note:
The student successfully executed, debugged, and verified the experiments, but this visible exchange mostly consists of short execution confirmations rather than independently worded technical explanations. Do NOT fabricate learner quotes or count terminology as deployed simply because an assistant introduced it. A useful next anchor is `conditioning`: have the student explain why a held-out wing may supply its own area record but not fitted shape parameters or the opposite hemisphere's data. Then have them distinguish a seed-dependent tie from a paired predictive win. A prior Week 04 HANDOFF/LEDGER was not available for verbatim term and prior carry-forward in this material; merge it if recovered rather than inventing priors.
