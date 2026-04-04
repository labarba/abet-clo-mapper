# ABET CLO Mapper

An [Agent Skill](https://agentskills.io) that maps Course Learning Outcomes (CLOs) to ABET Engineering Accreditation Commission (EAC) Student Outcomes (1) through (7) for accreditation documentation.

## What This Skill Does

Every engineering program seeking ABET accreditation must demonstrate how its courses address the seven Student Outcomes defined in the General Criteria. This means each course's learning outcomes need to be mapped to the relevant Student Outcomes, with written justifications that accreditation reviewers will read during a visit.

This skill encodes the reasoning process that experienced faculty use when performing that mapping. When loaded into an AI tool, it produces:

- A structured alignment table showing primary and secondary Student Outcome mappings for each CLO, with confidence ratings.
- Narrative justifications connecting specific language in each CLO to specific elements of the Student Outcome definitions.
- A coverage summary identifying which Student Outcomes the course addresses and which it does not.
- Flags for CLOs that are too vague to map confidently, along with suggested revisions.

The skill embeds the official ABET Student Outcome definitions verbatim, so the AI always reasons from the authoritative text rather than its own paraphrase. It also encodes important distinctions that take time to learn through committee experience: when a CLO maps to SO (1) versus SO (6), how SO (2) and SO (4) differ despite both mentioning societal impact, and when SO (7) is a genuine mapping versus an incidental one.

## What Is an Agent Skill?

An Agent Skill is an industry-standard format for giving AI tools reusable, domain-specific instructions. It is a Markdown file (`SKILL.md`) with a short header that tells the AI *when* to use it and a body that tells the AI *how* to perform the task.

Skills were introduced by Anthropic in October 2025 and published as an open standard in December 2025. They are now supported across Claude, ChatGPT, GitHub Copilot, Cursor, and other AI tools. A skill you write once works across platforms and improves over time as you refine it.

Think of a skill as a detailed rubric or lab manual, except the reader is an AI assistant rather than a human colleague.

## How to Use This Skill

### In Claude.ai (recommended starting point)

This is the simplest way to get started. No terminal or coding experience is required. There are two approaches, depending on whether you want the skill available everywhere or only within a specific project.

**Option A: Install account-wide via Customize (recommended)**

This makes the skill available in all your conversations and in Cowork.

1. Download this repository as a ZIP file (on the repository's main page, click the green **Code** button, then **Download ZIP**).
2. Open [claude.ai](https://claude.ai). In the left sidebar, click **Customize** (the toolbox icon), then go to **Skills**.
3. Click the **+** button, then **+ Create skill**, and upload the ZIP file.
4. The skill will appear in your Skills list. Make sure its toggle is turned on.
5. Start any conversation and ask Claude to map your CLOs. For example:

   > Here are the CLOs from my Thermodynamics syllabus. Map them to ABET Student Outcomes.
   >
   > 1. Apply the first and second laws of thermodynamics to analyze open and closed systems.
   > 2. Evaluate the performance of power cycles and refrigeration cycles using thermodynamic efficiency metrics.
   > 3. ...

Claude will recognize that the request matches the skill, load it, and produce the alignment table, narrative justifications, and coverage summary. You can also upload your syllabus as a PDF or paste your CLOs directly.

> **Note:** The ZIP file must contain the skill folder at the root level. If your ZIP contains `abet-clo-mapper/SKILL.md` (not just a loose `SKILL.md`), you're set.

**Option B: Add to a specific Project's knowledge base**

If you prefer to limit the skill to a particular project (for example, a project dedicated to your accreditation work):

1. Download the `SKILL.md` file from this repository.
2. Open or create a **Project** in Claude.ai.
3. In the Project's knowledge base, click **Add content** and upload the `SKILL.md` file.
4. Start a conversation inside that Project and ask Claude to map your CLOs.

This approach keeps the skill scoped to one project, which is useful if you have many skills and want to keep things organized. The skill will not be active in conversations outside this project.

### In Claude's Cowork (desktop agent)

If you installed the skill account-wide via Customize (Option A above), it is already available in Cowork — no additional setup needed.

If you prefer to work with the file directly, you can also place the `SKILL.md` file in the folder you point Cowork at (or in a subfolder). Then ask Cowork to map CLOs from a syllabus file in that same folder:

   > Read the syllabus PDF in this folder and map the course learning outcomes to ABET Student Outcomes.

Cowork will read both the skill and the syllabus, then produce the mapping.

### In ChatGPT

Because OpenAI has adopted the Agent Skills standard, you can use this skill in ChatGPT through a Custom GPT:

1. Open the `SKILL.md` file and copy its full contents (everything below the closing `---` of the header).
2. Go to [chat.openai.com](https://chat.openai.com), click your profile icon, then **My GPTs** → **Create a GPT**.
3. In the **Configure** tab, paste the contents of the skill into the **Instructions** field. You may also want to add the YAML header's description text at the top so the GPT knows when to apply these instructions.
4. Name the GPT something like "ABET CLO Mapper" and save it.
5. Open the GPT and paste your CLOs, or upload your syllabus.

The output format and reasoning will follow the same structure as in Claude.

### In Google Gemini

Gemini does not yet natively support the SKILL.md format, but you can achieve a similar result using a **Gem** (Gemini's equivalent of a custom assistant):

1. Open [gemini.google.com](https://gemini.google.com) and navigate to **Gems** (in the left sidebar, or via the Gem manager).
2. Create a new Gem. In the instructions field, paste the full body of the `SKILL.md` file (everything after the YAML header).
3. Save the Gem and open a conversation with it.
4. Paste your CLOs or upload your syllabus and ask for the mapping.

The Gem will follow the instructions in the same way, though the exact formatting of the output may differ slightly from Claude or ChatGPT.

### General approach for any AI tool

If your preferred AI tool is not listed above, the pattern is the same:

1. Find the tool's mechanism for persistent instructions (custom assistants, system prompts, project instructions, or similar).
2. Paste the contents of `SKILL.md` into that mechanism.
3. Provide your CLOs and ask for the mapping.

The skill is plain Markdown with no dependencies on any specific platform. It works wherever you can give an AI tool a block of instructions to follow.

## Tips for Getting Good Results

**Provide complete CLO text.** The more specific the CLO language, the more confident the mapping. "Understand thermodynamics" will get flagged as too vague; "Apply the first and second laws of thermodynamics to analyze energy conversion in open and closed systems" gives the AI enough to work with.

**Include context if you have it.** If your program expects this course to address specific Student Outcomes, mention that. The skill will check whether the CLOs actually cover those outcomes and flag any gaps.

**Review the output critically.** The skill produces well-structured mappings, but your domain expertise is the final quality check. Pay particular attention to Medium and Low confidence ratings; these are the cases where the AI is telling you it is uncertain and wants your judgment.

**Iterate.** If a mapping doesn't look right, tell the AI why and ask it to revise. The skill's reasoning framework means the AI can explain *why* it chose a particular Student Outcome, which makes it easy to have a productive back-and-forth.

## Customizing the Skill

This skill follows the 2025–2026 ABET EAC General Criteria. If your program operates under different criteria (such as CAC for computing, or ANSAC for applied science), you would need to replace the Student Outcomes reference section with the relevant criteria for your commission.

You can also add program-specific guidance. For example, if your department has agreed that certain courses are expected to address specific Student Outcomes, you could add a section like:

```markdown
## Program Expectations for This Course

The ME program curriculum map expects the following courses to
address the following Student Outcomes as primary:
- Thermodynamics I: SO (1), SO (6)
- Machine Design: SO (1), SO (2)
- Senior Design: SO (2), SO (3), SO (4), SO (5)

Flag any course whose CLOs do not cover its expected primary
Student Outcomes.
```

This kind of customization turns a general-purpose skill into one that reflects your program's specific accreditation strategy.

## Contributing

If you use this skill and find an edge case it doesn't handle well, or if you improve the reasoning for a particular Student Outcome distinction, contributions are welcome. Open an issue describing the case, or submit a pull request with your proposed change.

## License

This skill is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You are free to use, adapt, and share it, with attribution.

## Acknowledgments

Developed as part of the [GW Engineering AI Academy](https://www.seas.gwu.edu/ai-academy), a faculty development initiative at the George Washington University School of Engineering and Applied Science.

The ABET Student Outcome definitions referenced in this skill are from the [ABET EAC Criteria for Accrediting Engineering Programs, 2025–2026](https://www.abet.org/accreditation/accreditation-criteria/criteria-for-accrediting-engineering-programs-2025-2026/).
