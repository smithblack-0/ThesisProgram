# Thesis Program and Road/Paper Map

## What this is?

A roadmap to exploring a novel research direction on fully online extreme lenght sequence models using technology which has recently become viable. The intention is to exhibit an underexplored facet of intelligence on sequential learning models in the niche of lifelong learning. 

## Vision Statement

The vision statement is the broader deliberately abstract statement used to judge whether any proposed changes to the plan have distinctively wandered outside of scope. They also give a intuitive idea of the direction the research is intending to proceed. It is the intention behind what the thesis wishes to accomplish regardless of the precise mechanism.

The vision statement is

*Contribute to ML research a more pragmatic pathway to practically research permanently online, general-purpose sequential meta-learning systems. Give an impressive initial demonstration of a system which can encounter true novelty, infer the hidden structure behind it, and improve its predictions through simple indefinitely continued observation.*

This vision most relevantly along the language processing lines of literature, but also touches AGI and meta-learning threads.

## Program Introduction. 

This section introducing the program will cover theses, proxy objectives, and reasons this is now viable. The paper map then proceeds through a series of independently novel contributions intended to be formed into papers and largely already designed, each of which fits into providing infrastructure for the broader puzzle. Derisking is done by means of the independently publishable contributions. 


## Theses

These theses underlie the research program as a whole. Individual theses may be introduced with the papers being discussed later. The following are existance theses, on which the success of the integrated trajectory depend. 

* Models learn self-consistent latent worlds poorly when using next token prediction pretraining due to its tendency to heavily reward focusing on grammar. Improvement to pretraining and architecture to separately target this bottleneck will produce models better at deep thought. 
* Synthetic sequential data pretraining can improve the generalized learning behavior of a model in a manner that will transfer to real languages. 
* Decomposing model training into training a form of standardized latent state, then training another model to predict the next state, can greatly improve the performance of the process.

The way these fit together is the main thesis

*With the proper combination of synthetic pretraining data and a decomposition of the model it is possible to train a "generalized sequential learner" by training individual subtasks for standardization and separately learning how to adapt inputs into a usable latent space and how to predict the next state of the space*

### Target Demonstrations

A model that has never been trained on English is attached to it then acquires nontrivial English competence online while reading without any parameter updates. Statistical, gradientless tuning of embeddings is allowed for this demonstration. The success condition is improvement to above a bigram model from a semi-online zero-shot start.

## Why now?

Several things have prevented the testing and application of the theses at practical language sizes 

- Synthetic data: The generation of synthetic data of near-language-like quality with a realistically large vocabulary has not been possible previously. With innovations introduced in the upcoming paper, this may be overcome in the form of samples with latent trends expressed in fully synthetic languages.
- Model inhibitions.: Models capable of operating nearly permanently have simply not existed until the recent introduction of the deltanet layers. These may be able to generalize shorter training lengths nearly indefinitely due to only updating their memory on surprise. 
- Latent state pretraining: The novel form of synthetic data generation in use makes it possible to train converting inputs into a latent state and predicting the next latent state separately. This allows decomposition of generalized learning into one of calibrating inputs to familiar latent states, then modeling the complex interactions that can happen as the latent states transform. 

# Provisional paper map

Each paper must contribute independently. The broader program explains why the papers are being pursued together, but no paper relies on a later paper to establish its own value. Papers in this overview introduce themselves as 

- Overall role: The role the paper will contribute to the broader research program, usually in terms of infrastructure that enables later activity. 
- Immediate objective: What the paper itself will do. Later items stay within this region.
- Various elements to overview the paper. 

## 1. Decomposed Predictive Learning in Sequential Models

* **Overall role:** Establish why generalized sequential prediction should be treated as several coupled learning problems rather than only as end-to-end next-token prediction. In particular, motivate separating inference of a useful predictive state, evolution of that state, and realization of predictions back into the observable medium. This provides the theoretical reason later papers seek direct latent supervision rather than relying on the final observable loss to train every part of the process adequately.

* **Immediate objective:** Synthesize existing results from predictive information, causal-state theory, finite-capacity sequence modeling, and the observed syntax/semantics behavior of next-token prediction into an operational account of where training pressure goes in sequential models. Derive a decomposition of prediction into
  $$x_{\le t}\rightarrow z_t,\qquad z_{\le t}\rightarrow z_{t+1},\qquad (x_{\le t},z_{t+1})\rightarrow x_{t+1},$$
  and test one prediction of the account: that supplying direct pressure toward information shared across longer observable regions can accelerate or improve learning of structure that ordinary next-token prediction reaches only indirectly.

* **Imported foundations:**

  * Bialek, Nemenman & Tishby — predictive information and the distinction between past information and information useful for predicting the future.
  * Crutchfield & Young; Shalizi & Crutchfield — predictive causal states and the existence of sufficient latent representations of sequence history.
  * Löhr & Ay — prediction when sufficient representations cannot be afforded exactly.
  * Work relating attention and recurrent computation — finite models must transport and maintain selected information through an internal representation.
  * Empirical work on syntax versus semantics in next-token prediction — highly local and grammatical regularities can supply strong observable training signals before deeper contextual structure is learned.

* **Argument distillation:**

  * A sequential predictor cannot use the full raw past indiscriminately. Useful information from history must be retained in some reduced internal state, whether or not the implementation exposes a discrete latent variable.
  * Prediction therefore contains at least three conceptually different operations: infer predictive state from observations, evolve that predictive state, and express the resulting prediction through the observable system.
  * End-to-end next-token prediction trains the composition of these operations using only error measured at the observable endpoint.
  * Observable structure is not homogeneous. Some information is available and useful very frequently—for example local grammatical or lexical regularities—while other predictive structure becomes relevant only over longer intervals.
  * Because frequently available predictive information supplies correspondingly frequent opportunities for loss reduction, the endpoint objective need not train all parts of the composed problem at comparable rates. A model can become very good at the observable medium while remaining comparatively poor at representing or evolving the slower predictive state.
  * This does not imply that next-token prediction cannot learn latent structure. The claim is that its training pressure is poorly targeted when the desired capability depends disproportionately on that structure.
  * A direct objective on an intermediate predictive relationship should therefore change the learning dynamics even when the final task remains next-token prediction.

* **Information-dynamics analysis:** Develop the frequency-based treatment of remaining predictive uncertainty as an operational model of this imbalance. Information components are distinguished by how often evidence relevant to reducing them becomes available. Coupling between components allows progress on one class of information to affect others, but the rate of available training signal remains frequency dependent. The resulting dynamics provide a quantitative language for asking why easy, frequently exercised observable structure may be learned before slower latent relationships.

* **Concrete empirical test:** Add a deliberately simple auxiliary objective that rewards agreement between representations of two portions of the same underlying text while distinguishing unrelated portions. The current candidate uses pooled projected representations of the first and second halves of examples to form a batchwise matching problem: corresponding halves are positives and halves from other examples are negatives.

  The experiment is not intended to solve latent-state learning. It tests the narrower prediction that directly rewarding information shared across separated observations changes when useful nonlocal structure appears during pretraining. Compare ordinary next-token training against otherwise matched training with the auxiliary objective, examining learning rate, representation quality on the targeted relationship, and whether any benefit propagates to ordinary predictive performance.

* **Interpretation of outcomes:**

  * A positive result supports the claim that useful predictive structure can be materially underweighted by the ordinary endpoint objective and that direct intermediate supervision can alter the learning trajectory.
  * A result confined to the auxiliary task would show that the information can be extracted but would weaken the claim that the change improves the underlying predictor.
  * A null result would constrain the proposed imbalance mechanism rather than being rescued by later synthetic-data experiments.

* **Independent scientific value:**

  * provides an operational decomposition of sequential prediction into observation inference, latent evolution, and observable realization;
  * connects that decomposition to information availability at different effective timescales;
  * sharpens the claim about next-token prediction from “it focuses on syntax” into a statement about unequal training pressure within a composed prediction problem;
  * provides a simple empirical intervention capable of testing whether supplying more direct pressure to nonlocal predictive structure changes learning.

* **Contribution to the broader program:** Identifies the training interfaces the later program would ideally expose directly. If predictive-state inference, predictive-state evolution, and observable realization benefit from separate training pressure, then useful synthetic training data should expose both observable sequences and the latent process producing them. This creates the requirement addressed by Paper 2.

* **Boundary:** This paper does not claim that the particular auxiliary objective is the final training method, that predictive state has one uniquely correct representation, or that the later discrete latent-state construction is required by the theory. It does not rely on synthetic data, establish transfer from synthetic processes to language, prescribe the eventual recurrent architecture, or demonstrate the full decomposed learner. Its claim ends at the motivation and initial evidence for directly targeting internal predictive structure rather than evaluating training solely through the final observable prediction.


## 2. Generator for Latent–Observable Sequential Processes

* **Overall role:** Make the decomposition from Paper 1 experimentally accessible. Direct supervision of predictive state is only possible if the latent trajectory and the observable realization are both known, and the later program also needs to vary the hidden process and its expression independently rather than treating one corpus as an inseparable whole.

* **Immediate objective:** Introduce a configurable generator that produces correlated pairs of latent-state trajectories and rich grammar-dependent observable sequences causally generated from those trajectories.

* **Central contribution:** A reproducible stochastic generation system emitting
  $$(z_t, x_t),$$
  where $z_t$ is the complete latent state associated with the production of observable token $x_t$.

* **Latent-process construction:**

  * a generated process contains several simultaneously active latent cores;
  * each core has an independently configured latent-state size;
  * each core has an advancement process specified by configuration rather than a fixed identity such as short-, medium-, or long-term;
  * a core may advance on every emission;
  * alternatively, the number of emissions before advancement may be sampled from a configured distribution and range;
  * some cores or transition systems may vary by agent while others remain shared;
  * concrete dataset configurations may produce token-like, sentence-like, paragraph-like, or much longer timescales without embedding those concepts into the generator itself.

* **Observable-process construction:**

  * generated context-free grammars constrain valid expression;
  * terminal-vocabulary structures connect grammatical decisions to a large observable space;
  * latent-conditioned probability tables alter grammatical and lexical sampling;
  * contributions from multiple latent cores combine multiplicatively, so conditioning on an effect is direct and no joint table over complete latent configurations is required;
  * agent-specific behavior modifies selected latent transitions and expression preferences while leaving shared structure intact;
  * the observable space is substantially larger and more redundant than the latent space driving it.

* **Independent scientific value:** The generator permits controlled investigations that are difficult with natural data or fused synthetic systems, including:

  * holding a latent trajectory fixed while changing its observable expression, and the converse;
  * comparing agent-specific traversal of related latent processes;
  * varying latent complexity, grammar complexity, vocabulary size, redundancy, and timescale independently, so task difficulty is a controlled axis rather than a property of a fixed corpus;
  * constructing latent reconstruction, process identification, representation alignment, and translation-like tasks;
  * generating nonlinguistic grammar-dependent sequential processes as well as language-like ones;
  * computing the optimal predictor. Because sequences are generated from a known latent process with known transition and expression probabilities, the exact posterior over latent state given observations is obtainable, and with it the minimum achievable next-token loss. Results on this data can be reported as distance from an achievable floor rather than as uncalibrated perplexity — a property natural corpora cannot supply;
  * characterizing identifiability. Multiplicative combination admits latent configurations that are observationally near-equivalent, placing a principled floor on recoverability that can be measured per configuration.

* **Discusses:**

  * the exact timing relationship between $z_t$ and $x_t$;
  * configurable latent-core advancement distributions;
  * simultaneous latent cores operating over different sampled timescales;
  * agent-dependent and agent-independent components;
  * generated CFG construction;
  * terminal-vocabulary structures;
  * latent-conditioned probability tables and multiplicative combination;
  * causal sampling and paired output generation;
  * optimal-predictor computation and identifiability characterization;
  * configuration, seeding, reproducibility, reachability, and productivity.

* **Standalone claim:** The framework can generate long, rich, grammar-dependent observable processes paired with their underlying latent trajectories while preserving independent control over latent development, agent behavior, and observable expression, and while retaining the known-process properties required to calibrate difficulty and bound achievable performance.

* **Contribution to the broader program:** Turns Paper 1's abstract training interfaces into exact observable and latent targets, and supplies the controllable family of worlds from which Paper 3 can choose actual pretraining distributions.

* **Boundary:** This paper defines and demonstrates the generator. It does not choose the definitive large-scale dataset configuration, define the calibration object needed to attach models to unfamiliar vocabularies, solve statistical attachment, train the final model, or test English transfer.

---

## 3. Training Distributions for Latent Sequential Learning

* **Overall role:** Decide what experiences are actually used to train the decomposed learner. Paper 2 makes many latent–observable worlds possible; this paper selects and characterizes families of those worlds so the training data exercise latent-state inference, latent dynamics, and latent-conditioned expression across controlled changes in process, timescale, and observable system.

* **Immediate objective:** Release configured latent–observable process families at several controlled levels of difficulty and sequence scale, together with aligned training views, boundary metadata, calibration populations, and an explicit calibration object for each observable system.

* **Central contribution:** A set of reproducible training distributions organized into process or language units conceptually resembling
  $$\{\text{calibration}: C_L,\ \text{samples}: [(z_{1:T}, x_{1:T}),\ldots],\ \text{metadata}: \ldots\},$$
  where the learner-facing samples expose the exact decomposed targets and $C_L$ contains observation-side evidence from which a downstream attachment method can construct the interface for that language.

* **Training views:** Every learner-facing sequence retains aligned latent-state and observable-token streams. Loaders expose the views required for:

  * observation-history to current-latent prediction;
  * latent-history to next-latent prediction;
  * observation-history plus next latent state to next-token prediction;
  * complete composite recurrent training.

  Process, sample, reset, language, and calibration boundaries are explicit so different learners can interpret the same release without inferring hidden iterator semantics.

* **Distribution design:** Dataset configuration is itself part of the scientific object rather than a direct dump of all settings the generator can produce. The release varies latent complexity, grammar complexity, vocabulary redundancy, advancement timescales, agent-specific behavior, and sequence length in controlled families so failures can be localized rather than hidden inside one maximal mixture.

  The current candidate organization uses repeated samples from one generated language before the observable system changes, with agents varying more rapidly than languages. This creates nested variation: some process-specific structure must be inferred from the current sequence while language-level regularities remain available to calibration. The exact switching rates and mixture proportions remain design variables to be justified by the dataset analysis rather than assumed from the generator API.

* **Calibration object:** Each language supplies a calibration population substantially larger than the learner-facing sample used at one moment. The exported calibration object is computed from observation-side information that can in principle also be obtained from a natural corpus; latent labels remain available for the supervised training views but are not required as inputs to the later attachment procedure.

  Papers 3 and 4 are designed jointly around this boundary. Paper 3 owns which evidence is reliably supplied and how it is represented as a stable data object; Paper 4 owns the nongradient transformation from that object into model-facing input and output representations. Candidate evidence includes positional and co-occurrence frequency structure, but the exact representation is fixed only after the joint design establishes what is both reproducible from the dataset and useful for attachment.

* **Planned scale families:**

  * sequences of approximately 50,000 tokens;
  * sequences of approximately 200,000 tokens;
  * sequences of approximately 2,000,000 tokens;
  * releases of approximately comparable overall size so sequence length can be studied without automatically changing the total data budget by the same factor.

  These are scale families rather than the only scientific axes; separate collections may hold observable difficulty approximately fixed while changing latent complexity, or the converse, when that distinction is needed to interpret learning behavior.

* **Consumption and release:**

  * expose sizes, configurations, revisions, and process-family identity through documented Hugging Face repository tags;
  * retain generator configuration, seed, aligned fields, calibration data, and boundary metadata;
  * provide loading paths for each decomposed training view;
  * make the calibration object a first-class API unit passed to the attachment stage rather than hiding it inside one reference model implementation.

* **Independent scientific value:**

  * provides characterized long-form training distributions for latent-state inference, latent-dynamics learning, and latent-conditioned prediction;
  * converts the generator's broad configuration space into controlled experimental families whose difficulty axes can be studied separately;
  * establishes a reproducible observation-only calibration object paired with each changing observable system;
  * supplies long recurrent sequences and exact latent supervision without requiring the later model architecture.

* **Standalone claim:** Controlled families of latent–observable processes can be released as reproducible long-form training distributions with exact decomposed supervision and a standardized observation-side calibration object for each changing observable system.

* **Contribution to the broader program:** Supplies the actual synthetic pretraining experiences and the evidence interface required by Paper 4. It decides what the learner will practice; Paper 4 makes those changing observable systems attachable to one persistent model.

* **Boundary:** This paper does not claim that the calibration object is itself an embedding, does not choose the definitive nongradient reduction or output-head construction, and does not establish that the later learner succeeds. The intended pretraining device requires the attachment mechanism developed next, but the dataset claim is independently testable through reproducibility, controlled difficulty, known latent targets, and the statistical properties of the released process families.

---

## 4. Statistical Attachment to Unfamiliar Observable Systems

* **Overall role:** Make the changing observable systems in Paper 3 usable by a persistent learner. The training program deliberately does not preserve one vocabulary or observable basis, so a new language must be converted from its calibration evidence into a model-facing representation without retraining the learner's persistent parameters.

* **Immediate objective:** Develop and evaluate a nongradient calibration procedure that consumes the Paper 3 calibration object and constructs fixed-width input embeddings and the corresponding output interface for a previously unseen large discrete observation space.

* **Central contribution:** A statistical attachment mechanism
  $$C_L \rightarrow (E_L, H_L),$$
  where $C_L$ is the observation-only calibration object for language $L$, $E_L$ is the input representation supplied to the learner, and $H_L$ is the corresponding output representation or head. The transformation may be recomputed whenever the observable system changes without changing the persistent parameters of the downstream learner.

* **Scientific requirement:** The attachment must recover useful structure from statistics available before or outside the learner-facing sequence without being given the latent labels used for synthetic supervision. This keeps the synthetic training interface compatible with the final transfer setting, where the English corpus can supply observable statistics but cannot supply the generator's hidden state.

* **Current method direction:**

  * construct statistics retaining relationships among tokens across relative positions rather than representing tokens only by marginal frequency;
  * reduce the resulting language-specific structure nongradiently into a fixed-width model-facing representation;
  * use the same calibrated structure to define both the input embedding and the output side so a language switch does not require gradient training of a fresh vocabulary table;
  * support repeated repriming from a new calibration object while keeping calibration distinct from resetting or updating the learner's recurrent state.

  The exact statistics and reduction are research content of this paper rather than commitments inherited from the present overview.

* **Evaluation:** Synthetic languages provide controlled cases in which the observable basis can be replaced repeatedly while the generating structure is known. The paper evaluates whether the calibrated interface preserves enough information for downstream inference and prediction, how attachment quality changes with calibration population size and observable complexity, and which ambiguities cannot be resolved from the permitted statistics.

* **Independent scientific value:**

  * provides a reusable nongradient method for attaching models to unfamiliar large discrete observation spaces;
  * separates corpus-level statistical characterization from gradient learning of the sequential model;
  * makes input and output attachment a measurable component rather than silently folding vocabulary adaptation into the final model;
  * supplies a controlled way to study what information about an unfamiliar observation system is recoverable from unlabeled corpus statistics.

* **Standalone claim:** A useful model-facing input and output interface for a previously unseen large discrete observation system can be constructed from an explicit observation-only calibration object without gradient updates to the persistent learner.

* **Contribution to the broader program:** Completes the training substrate begun in Paper 3. Together, the dataset and attachment papers make it possible to train across repeatedly changing synthetic languages, and the same attachment contract provides the nongradient English interface required by the final transfer experiment.

* **Boundary:** This paper does not choose the latent-process training distribution, train the decomposed recurrent learner, or claim that a calibrated interface alone produces online acquisition. Papers 3 and 4 are scientifically co-designed, but they answer different questions: Paper 3 determines what evidence and training experiences exist; Paper 4 determines how the observation-side evidence becomes a usable model interface.

---

## 5. Decomposed Pretraining for an Online Language Model

* **Overall role:** Test whether the decomposition motivated in Paper 1 can be realized as a working long-sequence learning system using the training distributions and calibrated interfaces established by Papers 3 and 4. This paper owns the recurrent architecture, independent component training, and merge procedure; it does not need to rediscover the reason for decomposing the objective.

* **Immediate objective:** Train three recurrent models independently using exact latent supervision, merge them into one composite system, replace the synthetic statistical interfaces with learnable English interfaces, and complete a short composite training phase on FineWeb-Edu.

* **Central contribution:** A recurrent training and merge procedure implementing the three separately supervised operations, together with the finding that the resulting system reaches useful English competence after spending approximately 92% of its total token budget on synthetic latent processes and only the remaining fraction on English.

  **Observation encoder**
  $$x_{\le t} \rightarrow z_t$$
  The encoder observes the unfamiliar token sequence through the current token and predicts the latent state that generated that token. It is trained as a general online reducer from observable expression into a parsable latent representation.

  **Intelligence core**
  $$z_{\le t} \rightarrow z_{t+1}$$
  The core receives the true embedded latent-state history during independent pretraining and predicts the next latent state. It learns development within the reduced latent process without also having to decode the large observable vocabulary.

  **Observable decoder**
  $$x_{\le t},\ z_{t+1} \rightarrow x_{t+1}$$
  The decoder receives the existing token sequence together with the true embedded next latent state during independent pretraining and predicts the next token.

* **Independent training phase:**

  * all three stages are complete independent recurrent models rather than shallow heads around one shared network;
  * the generator and dataset supply exact teacher-forced targets for each stage;
  * only one component's training graph must reside in memory at a time;
  * each model can therefore train over substantially longer token regions than the complete composite system could fit;
  * each component has a direct objective and separately measurable failure behavior;
  * recurrent error-corrective mechanisms such as DeltaNets are preferred because the models must update and repair their internal process representations over long streams;
  * each component spends approximately 80% of its own budget in this phase.

* **Composite architecture:**

  * the encoder produces a probability distribution over latent states;
  * predicted state embeddings are formed through linear superposition;
  * the intelligence core consumes the inferred latent sequence and predicts a distribution over the next latent state;
  * the decoder receives the predicted next-state embedding;
  * token-side embeddings bypass the intelligence core and are reinjected at the decoder;
  * the bypass preserves detailed observable information that the reduced latent route is not intended to carry;
  * observable outputs repeatedly become concrete tokens, preventing the system from becoming an indefinitely branching continuous superposition.

* **Merge process:**

  * retain durable checkpoints for all three independently trained synthetic components;
  * assemble the complete token-to-latent-to-next-latent-to-token pipeline;
  * use the pretrained prediction interfaces or learned projections to connect the stages as implementation evidence recommends;
  * replace the synthetic calibrated embeddings and output heads with learnable English embeddings and heads;
  * perform the composite phase directly on FineWeb-Edu, without an intermediate merged synthetic phase;
  * this phase spends approximately the remaining 20% of budget, so English exposure is at fine-tuning scale rather than corpus scale;
  * allow computation and representations to migrate across the original boundaries;
  * treat the decomposition as an optimization and supervision strategy rather than a permanent purity constraint.

* **Preserved for later use:** The synthetic-only component checkpoints are retained before any English exposure. This paper's own objective does not require them; they exist so the transfer study can fork from the same components without English having entered the parameters.

* **Independent scientific value:**

  * demonstrates that independently supervised recurrent components can be trained over long sequences and assembled into a useful composite predictor;
  * separates observation inference, latent prediction, and observable realization into diagnosable component failures during pretraining;
  * tests whether the synthetic latent-supervision route remains useful after the components are connected and allowed to adapt jointly;
  * demonstrates whether a system trained overwhelmingly on synthetic latent processes can reach useful competence on a natural language at fine-tuning-scale token cost.

* **Discusses:**

  * the roles and contracts of the encoder, intelligence core, and decoder;
  * teacher-forced targets and timing;
  * parameter allocation among the three models;
  * long-sequence independent training;
  * recurrent error correction and DeltaNet-like mechanisms;
  * soft latent-state embeddings;
  * the observable embedding bypass;
  * budget accounting across independently trained components;
  * component checkpointing and reconstruction;
  * replacement of synthetic interfaces with learned English interfaces;
  * composite training on FineWeb-Edu;
  * component, pre-merge, post-merge, and English evaluations;
  * latent-route ablation, establishing whether the latent path remains load-bearing after merge;
  * whether accuracy improves as recurrent state accumulates while reading.

* **Standalone claim:** Exact latent supervision and long-sequence independent recurrent pretraining can produce components that merge into a useful English language model after only a comparatively small target-language training phase.

* **Contribution to the broader program:** Establishes that the complete decomposed route is trainable and mergeable under a lower-risk conventional-English completion, while preserving the synthetic-only checkpoints needed to ask the stronger transfer question without English entering the parameters.

* **Boundary:** This paper does not claim zero-shot English acquisition or prove that the system learned a domain-general acquisition procedure. English changes the model's persistent parameters during the final training phase, so the reading behavior measured here is not the capability Paper 6 tests and should not be read as evidence for it.

---

## 6. Semi-Online Zero-Shot English Acquisition

* **Overall role:** Test whether the capability generalizes beyond the family that produced it. Paper 5 establishes that the route can produce a working system; this stage asks whether what was learned is a process-acquisition mechanism or only a useful synthetic curriculum followed by favorable English adaptation. This is the culminating claim of the program and the point at which the theory arc either survives contact with a natural process or does not.

* **Immediate objective:** Resume from the preserved synthetic-only component checkpoints, complete composite training without English, reproduce the Paper 3 calibration-object contract from English observation statistics, apply the Paper 4 nongradient attachment method, and evaluate acquisition while reading.

* **Central contribution:** The transfer result — a system never parameter-trained on English acquiring English predictive competence through recurrent state alone — together with the benchmark required to distinguish generic online acquisition from conventional target-language training.

* **Alternative composite-training path:**

  * restore the encoder, intelligence core, and decoder checkpoints captured before FineWeb-Edu exposure;
  * assemble the same composite architecture studied in Paper 5;
  * conduct the composite phase using synthetic processes rather than English;
  * permit end-to-end adjustment across the merged system while continuing to exclude English from parameter training;
  * preserve the full three-model system for transfer rather than treating only the intelligence core as reusable.

* **English attachment:**

  * compute from the permitted English corpus an observation-only calibration object matching the contract established in Paper 3;
  * construct input embeddings and the output interface through the Paper 4 nongradient attachment method;
  * alter no persistent model parameters using English gradients;
  * allow the model to update only through its trained recurrent internal state while reading;
  * treat this as **semi-online zero shot** because corpus-level nongradient statistical preprocessing is permitted.

* **Benchmark:** The evaluation is a contribution in its own right, since no existing protocol distinguishes acquisition through state from acquisition through gradients.

  * define the exact semi-online zero-shot acquisition protocol;
  * implement the evaluation through the benchmark harness;
  * specify calibration, reset, intake, and evaluation boundaries;
  * measure predictive performance as a function of accumulated exposure, reading a long related corpus in successive chunks and testing whether average perplexity improves across them;
  * evaluate held-out next-token loss, perplexity, and accuracy;
  * include longer-range or semantic-continuity tests where they provide interpretable evidence;
  * test whether acquired information persists beyond recent local context;
  * compare against calibration-only, memory-reset, recent-context, and leakage controls;
  * distinguish nongradient statistical attachment from fine-tuning.

* **Outcome levels:** The attachment configurations are specified in advance so that a partial result localizes the failure rather than merely reporting one.

  * **Full claim:** nongradient attachment, competence acquired through recurrent state alone;
  * **Interface-limited:** components frozen, but embeddings and output heads trained. The acquisition machinery transferred and the statistical interface was the obstacle;
  * **Transfer-limited:** substantial component adaptation required, placing the result within conventional transfer and locating the contribution in the pretraining recipe.

* **Independent scientific value:**

  * tests transfer from synthetic latent-process learning to a natural sequential process;
  * evaluates whether a learned recurrent acquisition procedure can operate through a newly calibrated large vocabulary;
  * distinguishes improvement through internal online state from improvement through target-language gradient descent;
  * introduces a reusable benchmark for future semi-online acquisition systems;
  * provides direct evidence for or against the broader program hypothesis.

* **Discusses:**

  * the alternative continuation from the Paper 5 checkpoint boundary;
  * synthetic composite training;
  * English statistical calibration through the Paper 3 object and Paper 4 attachment method;
  * the semi-online zero-shot definition;
  * benchmark implementation and protocol;
  * exposure-length acquisition curves;
  * persistence and recent-context controls;
  * English-leakage controls;
  * pre-registered attachment configurations;
  * positive, partial, negative, and failure-mode interpretations.

* **Standalone claim:** A model never parameter-trained on English can be attached to it using only nongradient statistical calibration and can acquire nontrivial English predictive competence through continued reading.

* **Contribution to the broader program:** Provides the decisive test of whether the system learned a generic process-acquisition procedure rather than only a useful synthetic curriculum and English initialization.

* **Boundary:** The paper does not claim absolute zero-shot operation without prior corpus access. Statistical properties of the English process may be used to construct the interface, but English does not modify persistent model parameters before or during the acquisition evaluation.

---

## Relationship among the papers

* **Conceptual progression:**
  $$\text{decompose the learning problem} \rightarrow \text{make the latent/observable pieces measurable} \rightarrow \text{construct training distributions} \rightarrow \text{make changing observable systems attachable} \rightarrow \text{train the online learner} \rightarrow \text{test genuine transfer}$$

* **Program-level flow:**

  * Paper 1 motivates the decomposition and gives initial evidence that intermediate predictive structure can be underweighted by endpoint-only training.
  * Paper 2 builds the instrument that exposes exact latent and observable targets and makes the relevant factors independently controllable.
  * Paper 3 chooses and characterizes the synthetic training distributions, including the observation-only calibration object carried by each changing language.
  * Paper 4 turns that calibration object into nongradient input and output interfaces for unfamiliar observable systems.
  * Paper 5 instantiates the decomposition as a recurrent model and tests whether the synthetic route can produce a useful system under conventional English completion.
  * Paper 6 tests whether the synthetic-trained acquisition machinery and statistical attachment generalize to English without English gradients entering the persistent model.

* **Paper 3 / Paper 4 linkage:** These papers are developed jointly because the dataset must expose statistics that permit useful attachment, while the attachment method can only exploit evidence the dataset makes reproducibly available. Their publication boundary is the calibration object: Paper 3 owns the evidence and its data contract; Paper 4 owns the transformation of that evidence into a model interface.

* **Independent value and risk isolation:**

  * Paper 1 may establish a useful theory of decomposed predictive training even if the generator program ends.
  * Paper 2 may remain a useful process generator even if the selected training distribution fails.
  * Paper 3 may establish useful controlled latent-process training distributions and calibration data even if the chosen attachment method proves inadequate.
  * Paper 4 may establish a useful statistical attachment method even if the later recurrent architecture fails.
  * Paper 5 may remain a useful decomposed training method and English model even if zero-shot transfer fails.
  * Paper 6 may produce a major positive result, an informative partial result, or a rigorous negative result without being required to justify the earlier papers.

* **Checkpoint fork:**

  * Papers 5 and 6 begin from the same independently trained synthetic component checkpoints.
  * Paper 5 merges the components and completes training on English.
  * Paper 6 merges the components, completes training synthetically, and reserves English for semi-online zero-shot evaluation.

* **Publication rule:** Papers are separated by independently supportable changes in what has been established, not merely by software modules. A paper may rely on earlier results and interfaces, but its claim must not depend on a later paper succeeding. The broader AGI-oriented purpose belongs to the program spine and to each paper's overall role within that spine; it does not enlarge the standalone claim of an individual paper. In particular, Paper 5's reading behavior is measured with English in the parameters and is not evidence for Paper 6's claim.