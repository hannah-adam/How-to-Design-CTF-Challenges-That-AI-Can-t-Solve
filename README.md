# How-to-Design-CTF-Challenges-That-AI-Can-t-Solve
<img width="1508" height="848" alt="image" src="https://github.com/user-attachments/assets/ab6ccb40-7217-4345-af3c-ffbb3f0427f4" />

Every CTF challenge designer is now facing the same question. If AI agents can clear entire competitions autonomously, what does that mean for how we write challenges going forward? The answer isn’t to abandon CTFs — it’s to be more intentional about how we design them. Understanding what makes a challenge trivial for AI is exactly what allows challenge authors to build better ones.

The evidence is clear. At [BSidesSF 2026](https://ctftime.org/event/3108/), an autonomous agent solved all 52 challenges and won first place. A tool called [CTFAgent](https://www.sciencedirect.com/science/article/abs/pii/S2214212625003424), tested on PicoCTF challenges with GPT-4o and Gemini-2.5-Pro, outperformed 88% of human teams in fully automated mode and 94% in human-assisted mode. A specialized crypto agent called [KryptoPilot](https://arxiv.org/abs/2601.09129) achieved a 100% solve rate on the InterCode-CTF benchmark and solved 26 out of 33 cryptographic challenges across six live competitions. Multi-agent systems like [D-CIPHER](https://arxiv.org/abs/2502.10931) coordinate planner and executor agents to handle challenges across every category.

The pattern is consistent: challenges built on well-documented, recycled patterns are reliably solved by AI. The ones that hold up are those that demand something AI fundamentally struggles to provide. That gap is exactly where thoughtful challenge design comes in.

# Why Most Challenges Fall to AI

Understanding what makes a challenge AI-solvable is the foundation of designing ones that aren’t. AI models are trained on enormous datasets that include CTF writeups, exploit databases, security documentation, and source code. When a challenge follows a known pattern — a textbook buffer overflow, a standard SQL injection, or a well-documented cryptographic weakness — the AI doesn’t reason from first principles. It pattern-matches to something it has effectively seen before.

Researchers at NYU built a scalable benchmark called [NYU CTF Bench](https://arxiv.org/abs/2406.05590) to evaluate how well LLMs handle offensive security tasks, and found that models excel at challenges with clear, structured patterns but struggle significantly when problems require multi-step reasoning across unfamiliar territory. A separate study from [CTFusion](https://openreview.net/forum?id=2zQJHLbyqM) confirmed that existing benchmarks are vulnerable to data contamination — meaning AI agents can essentially retrieve solutions they were trained on. When the researchers used only live, never-before-seen challenges, agent performance dropped sharply.

This distinction matters for challenge authors: the goal isn’t to make challenges harder, it’s to make them less predictable.

# Design Principles for AI-Resistant Challenges

**Use novel, unpublished vulnerability types**

AI’s pattern-matching fails when there’s no pattern in its training data. The [CTFusion](https://openreview.net/forum?id=2zQJHLbyqM) research team proved this directly using a streaming evaluation framework with only live CTF challenges that had never appeared in training data — agent performance dropped significantly compared to benchmarks using recycled challenges. Custom applications with bespoke logic bugs, novel protocol implementations, or unique combinations of technologies force genuine reasoning rather than retrieval. This is the most reliable way to test real analytical ability in a jeopardy format, and it’s achievable within a standard jeopardy structure.

**Introduce ambiguity and judgment calls**

AI thrives when there’s a single clear success condition. Design challenges where the participant has to decide what the right question is, not just find the right answer. Incident response scenarios where you have to triage simultaneous alerts, forensics exercises where some evidence is misleading, or threat assessment challenges where you must weigh business impact against technical severity — these require contextual judgment that AI handles poorly. This kind of scenario-based design is directly achievable within custom CTF environments.

**Make the environment dynamic**

Static challenges are solved once and stay solved. Dynamic challenges change based on what the solver does or based on time. Attack-and-defense formats like DEF CON CTF finals use ticks of one to five minutes, with flags rotating each round. Teams have to maintain exploits, patch their own services, and adapt as opponents discover the same vulnerabilities. If the environment shifts, [the AI](https://www.simulationslabs.com/blogs/AI_Is_Solving_CTF_Challenges_in_Minutes) can’t just find a flag and move on — it has to adapt, and that’s where it tends to break down.

**Require real-world interaction**

Challenges that require interacting with live systems, services, or infrastructure that can’t be fully simulated in a prompt are significantly harder to automate. Any challenge that bridges textual reasoning with real-world state — whether that’s a running service, a live network, or an environment with genuine consequences for actions — raises the bar for AI substantially.

**Require team coordination**

Single-player challenges are the easiest to automate because there’s no coordination overhead. Formats that require real-time collaboration between people with different roles — network defense, forensics, stakeholder communication — are far harder for autonomous agents to handle. The challenge isn’t any single task. It’s the coordination between them.

# Practical Steps for Challenge Authors

**Rethink your scoring model**

If your CTF scores purely on flags captured, you’re optimizing for the behavior AI is best at. Consider scoring that also rewards process documentation, defensive actions, or time-to-detect metrics. Even within a jeopardy format, scoring adjustments that reward reasoning quality over speed make automation less of an advantage.

**Think about evidence requirements**

Requiring participants to show their work — not just submit a flag — lets you distinguish genuine understanding from automated solutions. [CSAW’s Agentic Automated CTF competition](https://www.csaw.io/agentic-automated-ctf) requires participants to submit full trajectories generated by their agents, including thoughts, actions, and observations. The same principle applies to human participants: when you can see how someone reached a solution, you learn far more about their actual capability.

**Design around novel, custom scenarios**

The most durable approach is to build challenges around original application logic, custom-built environments, or unique scenario contexts that don’t map to anything in published write-ups. This requires more upfront effort, but it’s the factor that most reliably resists both AI automation and recycled-solution shortcuts. Custom scenario-based design is where the quality of a challenge platform matters most.

# The Bigger Picture

Challenge design is ultimately about what you’re trying to measure. If you’re measuring whether someone can find a buffer overflow in a known-vulnerable binary using a well-documented technique, AI already does that reliably — as demonstrated by tools like the [ctf-agent](https://github.com/verialabs/ctf-agent) that won BSidesSF 2026. If you’re measuring whether someone can reason through an unfamiliar system, make judgment calls under ambiguity, and demonstrate real analytical thinking — that’s a design problem, not a format problem.

Jeopardy-style CTFs remain valuable for learning cybersecurity fundamentals, practicing technical concepts, community engagement, and beginner training. The format isn’t the limitation. What matters is whether the challenges inside it are designed to reward genuine skill or pattern retrieval. A well-designed jeopardy challenge with original scenarios and novel vulnerability types tests something AI genuinely can’t replicate.

The [best CTF challenges](https://www.simulationslabs.com/scenarios) going forward will be built around richer, more original scenarios — whether in jeopardy format, attack-and-defense, or custom simulation environments. They’ll test judgment alongside technical ability, and they’ll be designed with AI capabilities in mind from the start. That’s not a reason to move away from CTFs. It’s a reason to invest in building better ones.

*Simulations Labs helps organizations design and host CTF competitions, cyber drills, and simulation-based training.*

# FAQ

**Why are traditional CTF challenges becoming easier for AI to solve?**

Modern AI systems are trained on massive datasets that include CTF writeups, exploit techniques, source code, and security documentation. When challenges follow known patterns, AI can quickly recognize and apply familiar solutions without reasoning from first principles.

**What types of CTF challenges are most vulnerable to AI?**

Challenges based on well-documented, recycled patterns are most at risk — including:

* Standard buffer overflows matching published techniques
* Common SQL injections with known payloads
* Well-documented cryptographic weaknesses
* Challenges that have appeared in prior competitions or published writeups

These are vulnerable because AI models have effectively seen similar examples before, making them pattern-matching exercises rather than reasoning tests.

**What makes a CTF challenge AI-resistant?**

AI-resistant challenges typically require one or more of the following:

* Novel, unpublished vulnerability types with no training data equivalent
* Dynamic environments that change based on participant actions
* Human judgment and contextual decision-making
* Real-world system interaction beyond text-based reasoning
* Team coordination across different roles

These elements are achievable within jeopardy and scenario-based formats when challenges are purpose-built rather than recycled.

**Do dynamic environments really stop AI?**

They significantly raise the bar. Static challenges can be solved once and the solution reused. Dynamic environments continuously change based on time, participant actions, or system behavior — forcing competitors to adapt in real time rather than rely on fixed solutions.

**Why do novel vulnerabilities matter so much?**

AI systems rely heavily on pattern recognition. Custom applications, unpublished bugs, and unique system behaviors reduce the effectiveness of AI because there are no matching examples in training data. The [CTFusion](https://openreview.net/forum?id=2zQJHLbyqM) research team demonstrated this directly: when using only live, unseen challenges, AI agent performance dropped sharply compared to benchmarks using recycled content.

**Why is ambiguity important in challenge design?**

AI performs best when there is a single clear objective. Challenges involving ambiguous situations, conflicting evidence, or competing priorities force participants to make contextual decisions rather than execute a known procedure. This kind of judgment is genuinely difficult for current AI systems to automate reliably.

**Are jeopardy-style CTFs still effective?**

Yes — the format remains effective when challenges are designed thoughtfully. Jeopardy CTFs are valuable for:

* Learning cybersecurity fundamentals
* Practicing and developing technical skills
* Community engagement and accessibility
* Beginner and intermediate training

The key distinction is between challenges that test pattern retrieval and those that test genuine analytical reasoning. Jeopardy challenges built around novel, custom scenarios can be just as rigorous as any other format.

**How does team coordination help create AI-resistant competitions?**

Real-world cybersecurity work involves collaboration between people with different responsibilities — defense, forensics, communication, and leadership. Challenges that require genuine coordination and handoffs between roles are far more difficult for autonomous agents to handle effectively than single-player puzzles.

**What’s the most practical change challenge authors can make?**

Build original scenarios. The single most reliable way to resist AI automation is designing challenges around application logic, environments, and vulnerability patterns that don’t exist in published writeups or training data. This requires more upfront effort, but it’s also what produces challenges that genuinely test professional-level reasoning.
