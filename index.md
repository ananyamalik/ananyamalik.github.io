---
layout: about
---

## About Me

I am a third-year Computer Science PhD student at Northeastern University's [Khoury College of Computer Science](https://www.khoury.northeastern.edu/).

This past summer I interned as an Applied Research Intern at Adobe, working on latency optimization in Agentic Editing Design Loops with Arko Mukherjee, Junxuan Li, and Subhojyoti Mukherjee. Previously, I was a Software Engineer at Amazon (Seattle) within the [Selection Monitoring and Catalog Systems](https://www.amazon.jobs/content/en/teams/e-commerce-foundation/ascs) team. I hold an MS in CS from [Georgia Tech](https://www.gatech.edu/), where I conducted research with [Prof. Srijan Kumar](https://faculty.cc.gatech.edu/~srijan/) in the CLAWS Lab. I also serve as a research mentor at [SimPPL](https://simppl.org/).

## Research Interests

I design AI systems that are safer, more controllable, and socially and cognitively aligned. 

### 🔍 Interpretability & Safety
* **Instruction Hierarchy:** Studying how models compose and prioritize instructions when multiple, potentially conflicting instructions share a context.
* **Counterfactual Safety:** Examining why models default to context over their own safety priors, even when the context is toxic or harmful.
* **Behavioral Detection:** Identifying and neutralizing adversarial, harmful, or negative social behaviors in LLMs, including nuanced phenomena like [dog whistles](https://drive.google.com/file/d/1hYIJjy92jo9VgBmfIY3AZTr-KUbr0dTa/view) and [hate speech reasoning](https://ananyamalikk.substack.com/p/intent-to-hate).

### 🧩 Reasoning
* **Belief Updating in Reasoning Traces:** Studying how a model updates its belief state toward a final decision through metacognitive tokens in the chain of thought.
* **Robust Reasoning:** Developing lightweight interventions to ensure [consistent, human-aligned chain-of-thought processes](https://openreview.net/forum?id=v0XkjgeD6U&referrer=%5Bthe%20profile%20of%20Ananya%20Malik%5D(%2Fprofile%3Fid%3D~Ananya_Malik1)), including [chain-of-thought injection as an inference-time safety intervention](https://openreview.net/pdf?id=v0XkjgeD6U).
* **Cognitive-Inspired LLMs:** Drawing on human cognition to improve reasoning and complex problem-solving.

### 🤹🏼 Persona, Language & Alignment
* **Human Personas:** Investigating how models internalize human traits mechanistically and behaviorally[extracting persona subspaces via iterative nullspace projection](https://arxiv.org/abs/2610.04676).
* **Dialect & Linguistic Features:** Studying how [dialect](https://arxiv.org/abs/2410.20490), linguistic features, and identity cues shape model behavior, from [empathy variation](https://arxiv.org/abs/2510.10328) to [hate classification](https://aclanthology.org/2025.findings-emnlp.1357.pdf).
* **User Context:** Evaluating how demographics and identity signals shift model responses, including [gender and racial stereotypes](https://arxiv.org/abs/2311.14788) and [authority or roles in the speech](https://arxiv.org/abs/2602.07781), and where personalization helps or harms.
* **Cognitive & Social Alignment:** Grounding optimization in human cognition and using inference-time steering (activation patching, causal mediation) to mitigate bias and modulate behavior without retraining.


---

<div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1em;">
  <h2>Publications</h2>
  <div style="display: flex; gap: 0.5em;">
    <select id="filter-year" class="filter-select">
      <option value="all">All Years</option>
      <option value="2026">2026</option>
      <option value="2025">2025</option>
      <option value="2024">2024</option>
      <option value="2023">2023</option>
      <option value="2022">2022</option>
      <option value="2021">2021</option>
      <option value="2020">2020</option>
    </select>

    <select id="filter-conference" class="filter-select">
      <option value="all">All Conferences</option>
      <option value="Conference">Conference</option>
      <option value="Workshop">Workshop</option>
      <option value="Journal">Journal</option>
      <option value="Pre-print">Pre-print</option>
      <option value="Under Review">Under Review</option>
    </select>
  </div>
</div>

<div class="publications">

<div class="publication" data-year="2026" data-conference="Under Review">
  <div class="pub-header">
    <span class="tag review-tag">Under Review</span>
  </div>
  <p><strong>Malik, Ananya</strong>, Junxuan Li, Subhojyoti Mukherjee, Peter O’Donovan, Monami Banerjee, Anukriti Kumar, and Arko Mukherjee.
  <em>HALT: Hidden-State-Aware Learned Termination of Agentic Design Editing.</em></p>
</div>

<div class="publication" data-year="2026" data-conference="Under Review,Pre-print">
  <div class="pub-header">
    <span class="tag review-tag">Under Review</span>
  </div>
  <p><strong>Malik, Ananya</strong> and Mai ElSherief.
  <em>Extracting Persona Subspaces Through Iterative Nullspace Projection For Modulation.</em>
  <a href="https://arxiv.org/abs/2610.04676" target="_blank">📄 Paper Link</a></p>
</div>

<div class="publication" data-year="2026" data-conference="Under Review,Workshop">
  <div class="pub-header">
    <span class="tag review-tag">Under Review</span>
    <span class="tag conf-tag">NEMI 2026 (Abstract)</span>
  </div>
  <p>Guangyuan Weng, <strong>Ananya Malik</strong>, Germans Savcisens, Tamanna Urmi, and David Bau.
  <em>Mapping the Blind Spots: Cultural Asymmetries in LLM Geographic Representations.</em></p>
</div>

<div class="publication" data-year="2026" data-conference="Under Review">
  <div class="pub-header">
    <span class="tag review-tag">Under Review</span>
  </div>
  <p>Bangzhao Shu, <strong>Ananya Malik</strong>, and Mai ElSherief.
  <em>Angry Bots: Emotional Bias in Language Model Predictions.</em></p>
</div>

<div class="publication" data-year="2026" data-conference="Workshop">
  <div class="pub-header">
    <span class="tag conf-tag">ICLR 2026 Logical Reasoning Workshop</span>
  </div>
  <p><strong>Malik, Ananya*</strong>, Lindsay Smith*, Edward James Young, Puria Radmard, Cameron Tice, and Hannes Whittingham.
  <em>Chain-of-Thought Injection as an Inference-Time Safety Intervention.</em>
  <a href="https://openreview.net/forum?id=v0XkjgeD6U" target="_blank">📄 Paper Link</a></p>
</div>

<div class="publication" data-year="2026" data-conference="Pre-print">
  <div class="pub-header">
    <span class="tag conf-tag">Pre-print</span>
  </div>
  <p>Nazanin Sabri, <strong>Ananya Malik</strong>, Banghao Shu, Jason Jeffrey Snyder, Laurie Kramer, and Mai ElSherief.
  <em>“He gets to be the fun parent”: Understanding and Supporting Burnt-Out Mothers in Online Communities.</em>
  <a href="https://arxiv.org/abs/2602.07781" target="_blank">📄 Paper Link</a></p>
</div>

<div class="publication" data-year="2025" data-conference="Conference">
  <div class="pub-header">
    <span class="tag conf-tag">EMNLP Findings 2025</span>
  </div>
  <p><strong>Malik, Ananya</strong>, Nazanin Sabri, Melissa Karnaze, and Mai Elsherief.  
  <em>Are LLMs Empathetic to All? Investigating the Influence of Multi-Demographic Personas on a Model's Empathy.</em>  
  <a href="https://aclanthology.org/2025.findings-emnlp.1358/" target="_blank">📄 Paper Link</a></p>
</div>

<div class="publication" data-year="2025, 2024" data-conference="Conference,Workshop">
  <div class="pub-header">
    <span class="tag conf-tag">EMNLP Findings 2025</span>
    <span class="tag conf-tag">NeurIPS SafeGenAI Workshop</span>
    <span class="tag conf-tag">Oral Presentation</span>
  </div>
  <p><strong>Malik, Ananya</strong>, Sharma, Kartik, Ng Lynette Hui Xian, Bhatt, Shaily.  
  <em>Who Speaks Matters: Analysing the Influence of the Speaker’s Ethnicity on Hate Classification.</em>
    <a href="https://aclanthology.org/2025.findings-emnlp.1357/" target="_blank">📄 Paper Link</a></p>
</div>

<div class="publication" data-year="2023" data-conference="Pre-print">
  <div class="pub-header">
    <span class="tag conf-tag">Pre-print</span>
  </div>
  <p><strong>Malik, Ananya</strong>. 
  <em>Evaluating Large Language Models through Gender and Racial Stereotypes.</em>  
  <a href="https://arxiv.org/pdf/2311.14788" target="_blank">📄 Paper Link</a></p>
</div>

<div class="publication" data-year="2021" data-conference="Conference">
  <div class="pub-header">
    <span class="tag conf-tag">ITM Web Conference</span>
  </div>
  <p>Amogh Parab, <strong>Ananya Malik</strong>, Arish Damania, Arnav Parekhji. 
  <em>Successive Image Generation from a Single Sentence.</em>  
  <a href="https://www.itm-conferences.org/articles/itmconf/abs/2021/05/itmconf_icacc2021_03017/itmconf_icacc2021_03017.html" target="_blank">📄 Paper Link</a></p>
</div>

<div class="publication" data-year="2022" data-conference="Journal">
  <div class="pub-header">
    <span class="tag conf-tag">Elsevier</span>
  </div>
  <p> <strong>A. Malik</strong>, Y. Javeri, M. Shah, R. Mangrulkar. 
  <em>Impact Analysis of Covid 19 News Headlines on Global Economy.</em> Cyber-Physical Systems for COVID-19, Elsevier. 
  <a href="https://www.sciencedirect.com/science/article/abs/pii/B9780128245576000017" target="_blank">📄 Paper Link</a></p>
</div>

<div class="publication" data-year="2020" data-conference="Journal">
  <div class="pub-header">
    <span class="tag conf-tag">IJCA</span>
  </div>
  <p> <strong>A. Malik</strong>. 
  <em>Survey paper on applications of generative adversarial networks in the field of social media.</em>
  <a href="https://d1wqtxts1xzle7.cloudfront.net/93533194/ijca2020920728-libre.pdf" target="_blank">📄 Paper Link</a></p>
</div>

</div>

<style>
 
.filter-select {
  padding: 0.2rem 0.4rem;
  border: 1px solid #c5bbae;
  border-radius: 3px;
  background: #f5f0e8;
  font-family: "Computer Modern Serif", "Latin Modern Roman", "CMU Serif", Georgia, serif;
  font-size: 0.82rem;
  cursor: pointer;
  color: #2a2a2a;
}
.filter-select:hover {
  border-color: #27548A;
}
.publications {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.publication {
  background-color: transparent;
  border: none;
  box-shadow: none;
  padding: 0;
  margin-bottom: 0;
}
.publication:hover {
  transform: translateY(-2px);
  box-shadow: 0 3px 8px rgba(0,0,0,0.05);
}
.pub-header {
  margin-bottom: 0.1rem;
}
.tag {
  display: inline-block;
  padding: 0.15rem 0.5rem;
  margin-right: 0.3rem;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: 600;
  color: #fff;
  font-family: "Computer Modern Serif", "Latin Modern Roman", "CMU Serif", Georgia, serif;
}
.conf-tag {
  background-color: #CC7722;
}
.review-tag {
  background-color: #27548A;
}
.year-tag {
  background-color: #6c757d;
}
.publication p {
  margin: 0.1em 0 0 0;
  font-size: 0.95rem;
  line-height: 1.45;
}
</style>

<script>
const yearFilter = document.getElementById('filter-year');
const confFilter = document.getElementById('filter-conference');
const pubs = document.querySelectorAll('.publication');

function applyFilters() {
  const selectedYear = yearFilter.value;
  const selectedConf = confFilter.value;

  pubs.forEach(pub => {
    const years = pub.dataset.year.split(',').map(s => s.trim());
    const matchYear = (selectedYear === 'all' || years.includes(selectedYear));
    const confs = pub.dataset.conference.split(',').map(s => s.trim());
    const matchConf = (selectedConf === 'all' || confs.includes(selectedConf));
    pub.style.display = (matchYear && matchConf) ? 'block' : 'none';
  });
}

yearFilter.addEventListener('change', applyFilters);
confFilter.addEventListener('change', applyFilters);
</script>

---

## Academic Service & Groups

### Affiliations
* **NEU:** [CSG (Computation for Social Good) Lab](https://www.maielsherief.com/)
* [Geodesic Research](https://www.geodesicresearch.org/) | [MAIA](https://aialignment.mit.edu/) | [SimPPL](https://simppl.org/) | [CLAWS (Georgia Tech)](https://faculty.cc.gatech.edu/~srijan/)

### Teaching Assistance
* **NEU:** [CS 5200: Database Management Systems](https://www.khoury.northeastern.edu/people/martin-schedlbauer/) | [CS 4100: Foundations of AI](https://www.khoury.northeastern.edu/home/camato/4100summaryS25.html) (Spring 2025)
* **Georgia Tech:** CS 3600: Intro to AI (Spring/Fall 2022)

### Talks & Presentations
* **Lecture:** [Advanced Topics in AI](https://www.canva.com/design/DAGjgwNOPBE/Z09A59smG8vXAGvgaW7PFA/view?utm_content=DAGjgwNOPBE&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h7faf8a8774) (Slides)
* **NeurIPS SafeGenAI Workshop:** [Who Speaks Matters: Analysing the Influence of the Speaker’s Ethnicity on Hate Classification](https://neurips.cc/virtual/2024/workshop/84705#wse-detail-109375) (Presentation & Slides)