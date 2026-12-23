# AI-Enhanced Learning Design  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Artificial intelligence can support educators in designing engaging, adaptive, and inclusive learning experiences. This tutorial introduces how to use **Microsoft Copilot** and **Microsoft Foundry** to prototype lesson plans and modules that integrate AI responsibly.  
Rather than replacing instructional design, AI can assist in aligning learning outcomes, generating formative activities, and suggesting reflection prompts that encourage critical thinking.  
By the end of this tutorial, you’ll know how to co-design AI-enhanced learning experiences that remain human-centered, measurable, and pedagogically sound.

## What You’ll Learn
- Prototype AI-assisted learning activities using **Microsoft Copilot**.  
- Use **Microsoft Foundry** to test and refine AI-generated lesson components.  
- Align AI-generated content with measurable learning outcomes.  
- Integrate responsible AI reflection within instructional design workflows.  
- Document design decisions and ethical considerations in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).

## Tools You’ll Use
- **Microsoft Copilot for Word and Teams** – to generate, refine, and document lesson ideas collaboratively.  
- **Microsoft Foundry** (formerly Azure AI Studio) – to test prompts and evaluate generated educational content.  

## Prerequisites
- A Microsoft account with access to **Copilot**.  
- An Azure subscription for **Microsoft Foundry**. Azure bills you for the models you use, so check the price before you start.  
- **If you don’t see Copilot in Word:** it depends on your Microsoft 365 license. You can paste your text or table into [Copilot Chat](https://copilot.cloud.microsoft) and use the same prompts.  
- A course topic or lesson idea ready for development.  
- Familiarity with basic instructional design principles (learning outcomes, assessment, reflection).  

## Hands-On Build

### Step 1 – Define Learning Goals  
**What:** Open Word and ask Copilot:  
> “Generate 3 measurable learning outcomes for a 45-minute session on [your topic].”  
**Why:** Well-defined goals provide the foundation for aligned content and assessments.  
**Validate:** The outcomes are observable (using verbs like “analyze,” “apply,” or “evaluate”) and time-bound.

### Step 2 – Generate a Lesson Outline  
**What:** In the same document, prompt Copilot to:  
> “Create a three-part lesson outline (introduction, activity, reflection) aligned with these outcomes.”  
**Why:** This creates a structure that connects learning activities to objectives.  
**Validate:** The outline lists clear steps and expected learner actions for each phase.

### Step 3 – Prototype AI-Assisted Learning Activities  
**What:** Sign in at [ai.azure.com](https://ai.azure.com) and create a project. Go to **Build → Catalog → Model Catalog**, choose a chat model, and select **Deploy → Default settings**. The playground opens when the model is ready. Enter:  
> “Design a short activity where students use AI to practice [skill or concept], ensuring ethical and transparent use.”  
**Why:** This encourages the creation of responsible AI-driven learning tasks.  
**Validate:** The activity includes clear instructions, context, and responsible use guidelines.

### Step 4 – Refine for Inclusivity and Accessibility  
**What:** Ask Copilot in Word to review the activity and suggest revisions that improve accessibility and inclusivity.  
**Why:** Inclusive design ensures all learners can engage equally with AI tools and content.  
**Validate:** The revised version includes diverse examples, accessible language, and options for different learning preferences.

### Step 5 – Integrate Formative Assessment  
**What:** Ask Copilot to generate 2–3 formative assessment questions linked to each learning goal.  
**Why:** Assessments validate learning progress and reinforce measurable outcomes.  
**Validate:** Questions test comprehension and application rather than recall alone.

### Step 6 – Test Activity Prompts in Microsoft Foundry  
**What:** Copy any AI-related prompts from your activity into the **Foundry playground** to test results.  
**Why:** Testing ensures AI responses remain appropriate, accurate, and relevant to your learning context.  
**Validate:** Outputs align with your intended learning outcomes and maintain academic integrity.

### Step 7 – Add Reflection Prompts for Learners  
**What:** Ask Copilot to suggest 2–3 reflection questions that help learners think critically about AI use in the activity.  
**Why:** Reflection fosters metacognition and encourages responsible AI engagement.  
**Validate:** Questions invite learners to consider bias, decision-making, and ethical implications.

### Step 8 – Document Your AI-Enhanced Lesson  
**What:** Compile all materials—learning outcomes, activities, assessments, and reflections—into a single Word document.  
**Why:** Documentation ensures transparency and reproducibility for future use or peer review.  
**Validate:** The document clearly attributes AI-assisted sections and includes human oversight notes.

### Step 9 – Reflect on Responsible AI in Learning Design  
**What:** In `/deliverables/REFLECTION.md`, describe how AI contributed to your design process and how you ensured responsible use.  
**Why:** Reflection connects the design process to ethical and pedagogical reasoning.  
**Validate:** The reflection includes insights on transparency, inclusivity, and measurable outcomes.

## Responsible AI Checklist
| Principle | Design Question |
|------------|-----------------|
| **Bias** | Does the AI-generated content privilege certain perspectives or exclude others? |
| **Consent** | Are learners informed when interacting with or being evaluated by AI tools? |
| **Provenance** | Is it clear which lesson elements were AI-assisted vs. human-authored? |
| **Accessibility** | Do materials meet accessibility standards and support diverse learners? |
| **Contextual Risk** | Could AI-generated content mislead learners or introduce inaccuracies? |

## Validate & Troubleshoot
- **Outcomes not measurable?** Rephrase using Bloom’s Taxonomy verbs (e.g., “analyze,” “design,” “evaluate”).  
- **Copilot content too generic?** Add more context to prompts about audience and learning environment.  
- **Foundry output inappropriate?** Add instructions about tone and audience to your prompt.  
- **Accessibility gaps?** Use Microsoft’s Accessibility Checker to verify compliance.  

## Deliverable Checklist
- [ ] Defined measurable learning outcomes.  
- [ ] Generated and refined AI-assisted learning activities.  
- [ ] Added formative assessment and learner reflection prompts.  
- [ ] Documented design process and responsible AI reflections in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
