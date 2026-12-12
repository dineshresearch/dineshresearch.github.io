<section class="section">
  <div class="section-head">
    <span class="kicker">Profile</span>
    <h2 class="section-title"><i class="fa fa-user"></i> About</h2>
  </div>
  <p class="lede">I am a lead AI/ML engineer and applied researcher at <a href="https://www.jpmorganchase.com/" target="_blank" rel="noopener">JPMorgan Chase &amp; Co.</a> in Hyderabad, India, with <strong>11+ years of software engineering</strong> and <strong>8+ years of applied ML</strong>. My work centers on open-weight LLM post-training &mdash; SFT, RLHF, DPO and GRPO/RLVR with LoRA/QLoRA/PEFT &mdash; together with preference and verifier-grounded training data, held-out evaluation, distributed multi-GPU experiments and production inference benchmarks. I also build agent and evaluation platforms, and I care about trace-level failure attribution, reproducibility and evidence-based release decisions.</p>
  <p class="muted">I strongly believe in open science and reproducible research and actively publish code on my <a href="https://github.com/dineshresearch/" target="_blank" rel="noopener">GitHub profile</a>.</p>
</section>

<section class="section">
  <div class="section-head">
    <span class="kicker">Career</span>
    <h2 class="section-title"><i class="fa fa-briefcase"></i> Experience</h2>
  </div>

  <ol class="timeline">
    <li class="timeline-item">
      <div class="card exp-card">
        <div class="exp-top">
          <h3 class="exp-role">Senior AI/ML Associate</h3>
          <span class="exp-dates">Feb 2026 &ndash; Present</span>
        </div>
        <p class="exp-org"><strong>JPMorgan Chase &amp; Co.</strong> &middot; Hyderabad, India</p>
        <p>Lead applied AI research and technical delivery for QAAS, an agentic quality platform processing 100,000+ customer-care interactions/day; align operations, risk, compliance, product and engineering on research questions, success metrics and deployment controls.</p>
        <p><strong>BankAlign-RL:</strong> built a reproducible Qwen2.5-1.5B/3B banking-QA prototype using 4-bit QLoRA, TRL and structured evidence-grounded outputs across a seven-stage SFT/DPO/GRPO-RLVR experiment matrix, with synthetic banking transcripts and QA pairs, DPO pairs from label flips and hallucinated evidence, verifier ensembles and agent-/time-disjoint evaluation. Productized evaluation harnesses, rubric libraries, guardrails, retrieval patterns and model routing; contributed to $2M+ in annual operational savings.</p>
        <div class="tags">
          <span class="tag">GRPO / RLVR</span><span class="tag">4-bit QLoRA</span><span class="tag">Verifier Ensembles</span><span class="tag">Evaluation</span>
        </div>
      </div>
    </li>

    <li class="timeline-item">
      <div class="card exp-card">
        <div class="exp-top">
          <h3 class="exp-role">Machine Learning Advisor</h3>
          <span class="exp-dates">Jul 2024 &ndash; Feb 2026</span>
        </div>
        <p class="exp-org"><strong>Evernorth (Cigna)</strong> &middot; Hyderabad, India</p>
        <p>Architected AgentStack, a reusable enterprise agent platform with tool use, memory, multi-step planning, recovery paths, multi-agent coordination and human-in-the-loop oversight. Designed RAG and agent evaluation across hybrid retrieval, semantic chunking, embedding strategy, metadata filtering and reranking; ran model/provider bake-offs across quality, latency, cost and reliability &mdash; delivering 70% lower operational effort, $250K+ annual savings and 60% lower HR workload.</p>
        <div class="tags">
          <span class="tag">Agent Platforms</span><span class="tag">RAG Evaluation</span><span class="tag">Model Bake-offs</span>
        </div>
      </div>
    </li>

    <li class="timeline-item">
      <div class="card exp-card">
        <div class="exp-top">
          <h3 class="exp-role">Research Analyst</h3>
          <span class="exp-dates">Aug 2021 &ndash; Jul 2024</span>
        </div>
        <p class="exp-org"><strong>Toshiba Software</strong> &middot; Bangalore, India</p>
        <p>Ran distributed multi-GPU SFT/RLHF/DPO on Mistral-7B with PyTorch, Transformers/TRL, Accelerate, DeepSpeed/FSDP and LoRA/QLoRA/PEFT; designed preference data, reward signals, held-out evaluations and GPU benchmarks. Improved domain-QA accuracy 30&ndash;45% and preference alignment 25%+ with per-slice and adversarial ablations; benchmarked vLLM, TGI, Triton and TensorRT-LLM for quality, latency, throughput, cost and reliability.</p>
        <div class="tags">
          <span class="tag">SFT / RLHF / DPO</span><span class="tag">DeepSpeed / FSDP</span><span class="tag">vLLM</span>
        </div>
      </div>
    </li>

    <li class="timeline-item">
      <div class="card exp-card">
        <div class="exp-top">
          <h3 class="exp-role">IT Analyst, R&amp;D / Center of Excellence</h3>
          <span class="exp-dates">Oct 2014 &ndash; Aug 2021</span>
        </div>
        <p class="exp-org"><strong>Tata Consultancy Services</strong> &middot; Bangalore, India</p>
        <p>Built end-to-end ML pipelines covering ingestion, preprocessing, feature engineering, training, validation, error analysis and low-latency inference, deployed with CI/CD, Docker and AWS. Developed stereo-camera/LiDAR fusion with MobileNet SSD and Kalman filtering, reducing distance RMSE by 93.802&nbsp;mm and MAE by 83.453&nbsp;mm versus individual sensors; contributed to 8 AI/ML papers and 500+ citations.</p>
        <div class="tags">
          <span class="tag">ML Pipelines</span><span class="tag">Sensor Fusion</span><span class="tag">AWS</span>
        </div>
      </div>
    </li>
  </ol>
</section>

<section class="section">
  <div class="section-head">
    <span class="kicker">Research</span>
    <h2 class="section-title"><i class="fa fa-flask"></i> Selected Projects</h2>
  </div>

  <div class="grid">
    <article class="card project-card">
      <h3>BankAlign-RL &mdash; Evidence-Grounded SLM Post-Training</h3>
      <div class="tags">
        <span class="tag">GRPO</span><span class="tag">Qwen2.5</span><span class="tag">QLoRA</span><span class="tag">TRL</span>
      </div>
      <p>Reproducible banking-QA prototype with synthetic transcripts and QA pairs, DPO pairs from label flips, hallucinated evidence and wrong-speaker attribution, and rule/evidence/semantic/policy/consistency verifiers with critical false-PASS penalties.</p>
    </article>

    <article class="card project-card">
      <h3>MedQwen3B-Reasoner &mdash; Verifier-Guided Post-Training</h3>
      <div class="tags">
        <span class="tag">GRPO</span><span class="tag">Qwen 3B</span><span class="tag">PubMedQA</span><span class="tag">Unsloth 4-bit</span>
      </div>
      <p>GRPO experiments on a 3B model over medical QA and mathematical reasoning tasks with structured outputs to study domain reasoning and reward quality.</p>
    </article>

    <article class="card project-card">
      <h3>Enterprise Transcript Analysis &mdash; Serverless AI Pipeline</h3>
      <div class="tags">
        <span class="tag">AWS</span><span class="tag">SQS</span><span class="tag">Lambda</span><span class="tag">Glue</span>
      </div>
      <p>Event-driven transcript evaluation with SQS fan-out, Lambda routing and analysis workers, S3 results, Glue data-lake integration and CI/CD for large-scale processing.</p>
    </article>
  </div>
</section>

<section class="section">
  <div class="section-head">
    <span class="kicker">Peer-reviewed &amp; preprints</span>
    <h2 class="section-title"><i class="fa fa-book"></i> Publications</h2>
  </div>
  <p class="section-note">8 AI/ML papers &middot; 500+ citations</p>

  <ul class="pub-list">
    <li class="card pub-item">
      <span class="pub-year">2020</span>
      <div class="pub-body">
        <span class="pub-title">Stereo Camera and LiDAR Sensor Fusion-Based Collision Warning System for Autonomous Vehicles</span>
        <span class="pub-venue">Advances in Computational Intelligence Techniques, pp. 239&ndash;252, Springer Singapore</span>
      </div>
    </li>
    <li class="card pub-item">
      <span class="pub-year">2020</span>
      <div class="pub-body">
        <span class="pub-title">DeepTrackNet: Camera Based End to End Deep Learning Framework for Real Time Detection, Localization and Tracking for Autonomous Vehicles</span>
        <span class="pub-venue">Intelligent Computing, Information and Control Systems, pp. 299&ndash;307, Springer</span>
      </div>
    </li>
    <li class="card pub-item">
      <span class="pub-year">2018</span>
      <div class="pub-body">
        <span class="pub-title">ScaleNet: Scalable and Hybrid Framework for Cyber Threat Situational Awareness Based on DNS, URL, and Email Data Analysis</span>
        <span class="pub-venue">Journal of Cyber Security and Mobility</span>
      </div>
    </li>
    <li class="card pub-item">
      <span class="pub-year">2019</span>
      <div class="pub-body">
        <span class="pub-title">Enhanced Domain Generating Algorithm Detection Based on Deep Neural Networks</span>
        <span class="pub-venue">Deep Learning Applications for Cyber Security, pp. 151&ndash;173, Springer</span>
      </div>
    </li>
    <li class="card pub-item">
      <span class="pub-year">2019</span>
      <div class="pub-body">
        <span class="pub-title">A Survey on the Impact of DDoS Attacks in Cloud Computing: Prevention, Detection and Mitigation Techniques</span>
        <span class="pub-venue">Intelligent Communication Technologies and Virtual Mobile Networks, pp. 252&ndash;270, Springer</span>
      </div>
    </li>
    <li class="card pub-item">
      <span class="pub-year">2018</span>
      <div class="pub-body">
        <span class="pub-title">Novel Deep Learning Model for Traffic Sign Detection Using Capsule Networks</span>
        <span class="pub-venue">arXiv:1805.04424 &middot; 97.6% accuracy on GTSRB</span>
        <span class="pub-links"><a href="https://arxiv.org/abs/1805.04424" target="_blank" rel="noopener">paper</a></span>
      </div>
    </li>
    <li class="card pub-item">
      <span class="pub-year">2018</span>
      <div class="pub-body">
        <span class="pub-title">A Brief Survey on Autonomous Vehicle Possible Attacks, Exploits and Vulnerabilities</span>
        <span class="pub-venue">arXiv:1810.04144</span>
        <span class="pub-links"><a href="https://arxiv.org/abs/1810.04144" target="_blank" rel="noopener">paper</a></span>
      </div>
    </li>
    <li class="card pub-item">
      <span class="pub-year">2018</span>
      <div class="pub-body">
        <span class="pub-title">DeepImageSPAM: Deep Learning Based Image Spam Detection</span>
        <span class="pub-venue">arXiv:1810.03977</span>
        <span class="pub-links"><a href="https://arxiv.org/abs/1810.03977" target="_blank" rel="noopener">paper</a> &middot; <a href="https://github.com/dineshresearch/DeepImageSpam" target="_blank" rel="noopener">code</a></span>
      </div>
    </li>
  </ul>
</section>

<section class="section">
  <div class="section-head">
    <span class="kicker">Foundation</span>
    <h2 class="section-title"><i class="fa fa-graduation-cap"></i> Education</h2>
  </div>

  <div class="edu-grid">
    <div class="card edu-card">
      <span class="badge-year">2017 &ndash; 2019</span>
      <h3>M.Tech., Automotive Electronics</h3>
      <p class="edu-school">Amrita Vishwa Vidyapeetham, Coimbatore</p>
      <p class="edu-meta">CGPA 8.6/10 &middot; Deep Learning (A+), Reinforcement Learning (A+), Multi-Sensor Data Fusion (A+)</p>
    </div>
    <div class="card edu-card">
      <span class="badge-year">2010 &ndash; 2014</span>
      <h3>B.Tech., Electronics &amp; Communication Engineering</h3>
      <p class="edu-school">JNTU, Hyderabad</p>
      <p class="edu-meta">CGPA 7.84/10</p>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-head">
    <span class="kicker">Toolbox</span>
    <h2 class="section-title"><i class="fa fa-cogs"></i> Skills</h2>
  </div>

  <div class="skills-grid">
    <div class="card skill-group">
      <h3>LLM Post-Training &amp; RL</h3>
      <div class="chips">
        <span class="chip">open-weight LLMs</span><span class="chip">SFT</span><span class="chip">RLHF</span><span class="chip">DPO</span><span class="chip">GRPO</span><span class="chip">RLVR</span><span class="chip">PPO</span><span class="chip">preference optimization</span><span class="chip">reward modeling</span><span class="chip">verifier ensembles</span><span class="chip">reward-hacking analysis</span><span class="chip">LoRA/QLoRA/PEFT</span><span class="chip">4-bit QLoRA</span>
      </div>
    </div>
    <div class="card skill-group">
      <h3>Training Data &amp; Evaluation</h3>
      <div class="chips">
        <span class="chip">synthetic instruction data</span><span class="chip">multi-turn data</span><span class="chip">structured outputs</span><span class="chip">preference pairs</span><span class="chip">counterexamples</span><span class="chip">quality filtering</span><span class="chip">dataset versioning</span><span class="chip">contamination controls</span><span class="chip">agent-/time-disjoint splits</span><span class="chip">held-out suites</span><span class="chip">LLM-as-a-judge</span><span class="chip">error taxonomy</span>
      </div>
    </div>
    <div class="card skill-group">
      <h3>Models, Training &amp; Inference</h3>
      <div class="chips">
        <span class="chip">Mistral-7B</span><span class="chip">Qwen2.5 / Qwen 3B</span><span class="chip">PyTorch</span><span class="chip">Transformers</span><span class="chip">TRL</span><span class="chip">Accelerate</span><span class="chip">DeepSpeed</span><span class="chip">FSDP</span><span class="chip">GPU optimization</span><span class="chip">quantized serving</span><span class="chip">vLLM</span><span class="chip">TGI</span><span class="chip">Triton</span><span class="chip">TensorRT-LLM</span>
      </div>
    </div>
    <div class="card skill-group">
      <h3>Production Engineering &amp; Agents</h3>
      <div class="chips">
        <span class="chip">Python</span><span class="chip">SQL</span><span class="chip">C/C++</span><span class="chip">FastAPI</span><span class="chip">AWS</span><span class="chip">Docker</span><span class="chip">Kubernetes/OpenShift</span><span class="chip">CI/CD</span><span class="chip">MLflow</span><span class="chip">tool/function calling</span><span class="chip">structured outputs</span><span class="chip">observability</span><span class="chip">traceability</span>
      </div>
    </div>
    <div class="card skill-group">
      <h3>AI-Assisted Engineering</h3>
      <div class="chips">
        <span class="chip">Claude Code</span><span class="chip">GitHub Copilot</span><span class="chip">Codex</span><span class="chip">Cursor</span><span class="chip">AI-first workflows</span><span class="chip">rapid prototyping</span><span class="chip">code generation and review</span>
      </div>
    </div>
    <div class="card skill-group">
      <h3>Leadership, Safety &amp; Governance</h3>
      <div class="chips">
        <span class="chip">architecture and design reviews</span><span class="chip">code reviews</span><span class="chip">mentoring</span><span class="chip">workshops</span><span class="chip">cross-functional delivery</span><span class="chip">prompt-injection defenses</span><span class="chip">data provenance</span><span class="chip">auditability</span><span class="chip">human approval boundaries</span><span class="chip">secure data handling</span>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-head">
    <span class="kicker">Credentials</span>
    <h2 class="section-title"><i class="fa fa-trophy"></i> Certifications &amp; Recognition</h2>
  </div>

  <ul class="cert-list">
    <li><i class="fa fa-cloud"></i> AWS Certified Generative AI Developer &ndash; Professional (AIP-C01)</li>
    <li><i class="fa fa-windows"></i> Microsoft Certified: Azure AI Engineer Associate</li>
    <li><i class="fa fa-windows"></i> Microsoft Certified: Azure Data Scientist Associate</li>
    <li><i class="fa fa-car"></i> Udacity Self-Driving Car Nanodegree</li>
    <li><i class="fa fa-trophy"></i> 1st Prize, Innohack 2025</li>
    <li><i class="fa fa-trophy"></i> Runner-up, AgentMax Hackathon</li>
    <li><i class="fa fa-trophy"></i> 3rd Prize, Seneca Global Hackathon</li>
  </ul>
</section>
